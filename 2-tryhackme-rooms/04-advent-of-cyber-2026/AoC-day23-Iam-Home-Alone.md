# IAM Home Alone

**Category:** Cloud Security / AWS IAM
**Date Completed:** 2026-12-24
**Room Link:** [FILL FROM LAB]

## Room Overview

An Advent of Cyber 2026 cloud security challenge focused on AWS IAM enumeration, role assumption (Switch Role), S3 bucket object retrieval, and invoking a Lambda function to unlock the final flag.

## Key Concepts Learned

- AWS IAM users, policies, roles, and trust relationships
- Least-privilege enumeration via AWS Console and CloudShell
- `sts:AssumeRole` and Switch Role mechanics
- Reading S3 bucket objects using temporary role credentials
- Invoking AWS Lambda functions via console Test feature
- Role chaining (`PowerPlantAuditRole` → `PowerPlantOpsRole` → Lambda execution)

## Practical Answers / Notes

- Total IAM users in account: `6`
- First role found: `PowerPlantAuditRole`
- Access code inside vault (`password.txt`): `TechoWasHere99`
- Second role found (`ops-access.txt`): `PowerPlantOpsRole`
- Final Flag: `THM{th3_f1n4l_sh0wd0wn}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | AWS Console → IAM → Users | Counted total IAM users (`6`) |
| 2 | Expanded `TempUserPolicy` permissions | Identified scoped `sts:AssumeRole` permission |
| 3 | `aws iam list-roles --query "Roles[*].RoleName" --output text` | Listed all IAM roles in the account |
| 4 | `aws iam get-role --role-name THM-Invoke-Event` | Checked trust policy (identified as EventBridge role, not target) |
| 5 | Console → Switch Role (`PowerPlantAuditRole`) | Assumed first role with S3 read permissions |
| 6 | `aws s3 ls` | Discovered bucket `wareville-powerplant-vault-460742884384` |
| 7 | `aws s3 ls s3://wareville-powerplant-vault-460742884384/` | Listed objects: `password.txt`, `ops-access.txt`, `powerplant-status.txt`, `techo-notes.txt` |
| 8 | `aws s3 cp s3://wareville-powerplant-vault-460742884384/password.txt .` | Downloaded password file |
| 9 | `cat password.txt` | Retrieved access code `TechoWasHere99` |
| 10 | `aws s3 cp s3://wareville-powerplant-vault-460742884384/ops-access.txt .` | Downloaded ops-access file |
| 11 | `cat ops-access.txt` | Retrieved second role name `PowerPlantOpsRole` |
| 12 | Console → Switch Role (`PowerPlantOpsRole`) | Assumed Ops role with Lambda invoke permissions |
| 13 | AWS Lambda → `PowerPlantUnlock` → Test with `{"password": "TechoWasHere99"}` | Executed function and retrieved final flag `THM{th3_f1n4l_sh0wd0wn}` |

## Tools Used

- AWS Console (IAM, S3, Lambda, Switch Role)
- AWS CloudShell (`aws iam`, `aws sts`, `aws s3` CLI)

## SOC Analyst Perspective (Key Takeaways)

Cloud identity is the new perimeter. This room reinforces why SOC analysts must monitor:

- `sts:AssumeRole` calls and unusual role-chaining patterns (CloudTrail `AssumeRole` events)
- Access to sensitive S3 buckets and object downloads (`GetObject`, `ListBucket`)
- Unexpected Lambda invocations and payload parameters
- Trust relationship misconfigurations that allow privilege escalation via role assumption
