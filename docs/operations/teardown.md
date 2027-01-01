# Teardown

How to remove what this repo deployed, what is kept, and what can go wrong. The evidence behind the numbers is in [evidence/teardown-proof.md](../evidence/teardown-proof.md) (a read-only `terraform plan -destroy`, nothing applied).

**Status:** the baseline stack was destroyed on **2027-01-01**: `Destroy complete! Resources: 45 destroyed.` (run by hand in the terminal, confirmed with `yes`, no `-auto-approve`). The guardrails stack was not touched. The pre-destroy evidence is kept in [docs/evidence/](../evidence/README.md).

**Verification status:** the destroy, the read-only scan and the post-teardown `verify.ps1` below are real (2027-01-01). Items still marked *pending* or *not recorded* were not checked that day and are said so. The scan used the read-only `sandbox-audit` profile only.

## Result of the real run (2027-01-01)

A read-only scan of all **17 enabled regions** right after the destroy (`describe` and `list` calls only, nothing changed):

| Resource type | Regions checked | Found | Expected? |
| --- | --- | --- | --- |
| CloudTrail trails | 17 | 0 | Yes: `baseline-trail` is gone |
| GuardDuty detectors | 17 | 0 | Yes |
| Security Hub | 17 | Not subscribed in every region | Yes |
| Config recorders | 17 | 0 | Yes |
| KMS customer-managed keys | 17 | 3, all `PendingDeletion`, deletion date 2027-01-08 (about 23:14 UTC) | Yes: the 3 baseline keys, inside the 7-day window |
| KMS aliases `alias/baseline-*` | 17 | 0 | Yes: removed at once |
| S3 buckets (global list) | account-wide | 0 | Yes: the log bucket is gone (the guardrails stack has no bucket) |
| SNS topics | 17 | 0 | Yes |
| EventBridge rules (non-default) | 17 | 0 | Yes: the 6 alert rules are gone |
| EC2 instances | 17 | 0 | Yes |
| EBS volumes | 17 | 0 | Yes |
| EBS snapshots (owned by the account) | 17 | 0 | Yes |
| Elastic IPs | 17 | 0 | Yes |
| NAT gateways (not deleted) | 17 | 0 | Yes |
| Load balancers (ALB/NLB and classic) | 17 | 0 | Yes |
| Default VPCs | 17 | 0 | Yes: deleted on 2026-11-20 ([ADR-020](../decisions/020-delete-default-vpcs.md)) |

Nothing unexpected and nothing that bills was found. The only remains are the 3 KMS keys, which are deleted for good on 2027-01-08. `terraform -chdir=infra/baseline state list` is empty.

**The destroy itself:** it took about **3 minutes** (16:13 to 16:16 MT) with **no retries**. That is far under the 10 to 30 minutes expected. **Alert emails received during the destroy: 0** (Gmail checked: no SNS emails since 2027-01-01). The doc had predicted a few `[SECURITY ALERT]` emails; none came. The alert rules, the SNS topic and the things they watch (trail, recorder, KMS keys, log bucket) are all in the same stack, so the destroy removed the alerting path together with what it watched. That is a design limit, not a one-off: see threat #22 in the [threat model](../threat-model.md).

**Post-teardown `verify.ps1`** (run by hand, 2027-01-01 23:45 UTC, the time printed in the output): guardrails **8/8 PASS**, baseline **0/27** (expected: every baseline resource is removed), total **8/35**. That is the intended picture of "baseline gone, guardrails kept". The raw output is in [post-teardown-verify-output.txt](../evidence/post-teardown-verify-output.txt) (account ID redacted by the script). Note that `verify.ps1` errors on a missing log bucket instead of reporting "not found" (the `CliArgs` null errors); that is on the v1.1 list in the README.

**Not checked on 2027-01-01:** the guardrails resources by the read-only scan (only the baseline side was scanned; `verify.ps1` covers them).

## Two levels

| Command | Destroys | Keeps | Use when |
| --- | --- | --- | --- |
| `.\make.ps1 destroy` | The **baseline** stack: CloudTrail, the log bucket (and every log), 3 KMS keys, GuardDuty, Security Hub and its standards, Config, the SNS topic and the 6 alert rules (45 resources) | The **guardrails** stack: budget, password policy, account S3 Block Public Access, Access Analyzer, EBS encryption default, security contact, support role, SSM sharing block. All free | Done demoing; stop the billing. **This is the normal teardown** |
| `.\make.ps1 destroy-all` | Both stacks, including the $10 budget. You must type `destroy-all` to continue | Nothing | Retiring the account for good. Think twice: the budget alarm is your cost safety net |

Both always print what will be deleted and wait for you to type `yes`. There is no `-auto-approve` anywhere.

## Before you destroy

The destroy **erases the audit trail** (log bucket with `force_destroy = true`) and GuardDuty's findings. Capture what you want to keep first:

1. Run the evidence again if the account changed since the last run, and commit the output: `.\scripts\verify.ps1 -OutFile docs\evidence\verify-output.txt` and the `validate-logs` command in [evidence/README.md](../evidence/README.md).
2. Take the README screenshots (see the README section "Screenshots"): the Security Hub scorecard and the GuardDuty finding only exist while the stack does.
3. Make sure the other projects that rely on this baseline are finished or know it is going away.
4. Log in and confirm the account: `aws sso login --profile sandbox-admin`, then `aws sts get-caller-identity --profile sandbox-admin`.

## Destroy the baseline

```powershell
.\make.ps1 plan-baseline        # optional: confirm there is no drift first
.\make.ps1 destroy              # prints the 45 resources, waits for yes
```

Expect it to take **10 to 30 minutes** (the real run on 2027-01-01 took about 3 minutes), mostly Security Hub (its standards were slow to create, so they may be slow to delete). If a step times out, run `.\make.ps1 destroy` again; Terraform continues where it stopped.

## What can slow or block it

| Item | What happens | What to do |
| --- | --- | --- |
| **Log bucket** | `force_destroy = true`: Terraform deletes every object, every noncurrent version and every delete marker, then the bucket. A versioned bucket takes longer | Nothing. The logs are gone for good; this is the accepted sandbox trade-off (threat model #12) |
| **KMS keys** | Deletion is *scheduled*, not instant: each of the 3 keys sits in `PendingDeletion` for **7 days** and can be recovered in that time. Aliases are removed at once | To undo within 7 days: `aws kms cancel-key-deletion --key-id <KEY_ID> --profile sandbox-admin`, then re-enable. *Pending:* whether a key in `PendingDeletion` is billed is unverified; check Cost Explorer a week later |
| **Security Hub, then Config (order)** | Terraform destroys the standards, then the hub, then Config's recorder status, delivery channel and recorder. This order is set by `depends_on` in the code | Do not stop Config by hand first: Security Hub's controls would lose their data source mid-destroy |
| **Config service-linked role** | Deleting it is asynchronous and can fail with a "role in use" conflict while Config shuts down (*unverified*: the 2027-01-01 run needed no retry, so no conflict was seen) | Wait a few minutes and run `destroy` again. The role is free either way |
| **Alert emails** | The destroy itself calls `StopConfigurationRecorder` and friends, and the six alert rules are removed in parallel, so you might expect a few `[SECURITY ALERT]` emails during the destroy | **Observed on 2027-01-01: none (0).** The rules and topic are destroyed in the same run as what they watch. Do not rely on alerts to prove a teardown; use the scan and `verify.ps1` |
| **State file** | State is local (`infra\baseline\terraform.tfstate`, gitignored). If it is lost, Terraform cannot find the resources | Keep the file until the destroy finishes (remote state is a production improvement) |

## After the destroy: verify

Each command should show the resource is gone. Status after the 2027-01-01 run: the first six were **verified** (by the equivalent read-only calls with `sandbox-audit` in all 17 regions, and `state list` locally); the last one, `verify.ps1`, was **verified** too (8/8 guardrails pass, 0/27 baseline, see above):

```powershell
terraform -chdir=infra/baseline state list                                      # empty
aws cloudtrail describe-trails --region us-east-1 --profile sandbox-admin       # no baseline-trail
aws guardduty list-detectors --region us-east-1 --profile sandbox-admin         # empty list
aws securityhub describe-hub --region us-east-1 --profile sandbox-admin         # an error: account is not subscribed
aws configservice describe-configuration-recorders --region us-east-1 --profile sandbox-admin   # empty
aws kms list-aliases --region us-east-1 --profile sandbox-admin --query "Aliases[?starts_with(AliasName,'alias/baseline-')]"   # empty
.\scripts\verify.ps1
```

`verify.ps1` should now fail the **baseline** rows and still pass the **guardrails** rows: that is the correct picture of "baseline gone, guardrails kept" (confirmed on 2027-01-01: 8/8 and 0/27). The 3 keys are deleted on 2027-01-08.

Cost afterwards: the guardrails stack is free. *Pending:* check Cost Explorer a few days later to confirm the daily cost is back to $0.00, and after 2027-01-08 to settle whether a key in `PendingDeletion` was billed.

## Redeploying

A new `apply-baseline` creates everything again, with a **new log bucket name** (the random suffix is generated fresh). Old logs are not restored. Security Hub's two standards take about 20 minutes to become `READY` again ([deploy.md](deploy.md)), and the alert subscription must be confirmed again (the new subscription is pending).

## Default VPCs (not part of Terraform)

The default VPCs in every enabled region were deleted on 2026-11-20 with `scripts\delete-default-vpcs.ps1` (decision [ADR-020](../decisions/020-delete-default-vpcs.md), [evidence](../evidence/default-vpc-deletion.md)); 0 remain. They are not in Terraform state, so no destroy touches them. To bring one back (free, seconds): `aws ec2 create-default-vpc --region <REGION> --profile sandbox-admin`.
