# Daily Learning Log — Day 23

**Date:** 2026-12-24
**Platform:** TryHackMe
**Day:** Day 23
**Rooms Completed Today:** 1
**Current Streak:** 23 Days 🔥

---

## 🕐 Today's Activities

| Room | Category | Status |
| :--- | :--- | :--- |
| AoC 2026 — Day 23: IAM Home Alone | Cloud Security / AWS IAM | ✅ |

---

## 🎯 What I Learned

### AWS IAM Fundamentals

- IAM users, policies, roles, and trust relationships.
- `sts:AssumeRole` mechanics → **Switch Role** in Console.
- Least-privilege enumeration via AWS Console and CloudShell.
- **S3 bucket object access** using temporary role credentials.
- **AWS Lambda invoke** via Console Test feature.
- **Role chaining:** `PowerPlantAuditRole` → `PowerPlantOpsRole` → Lambda execution.

### Attack Chain Observed

1. Enumerate IAM users (`aws iam list-users`) → 6 users found.
2. Inspect `TempUserPolicy` → scoped `sts:AssumeRole`.
3. List roles (`aws iam list-roles`) → found `PowerPlantAuditRole` (S3 read).
4. Switch Role → list S3 bucket `wareville-powerplant-vault-460742884384`.
5. Download `password.txt` → access code `TechoWasHere99`.
6. Download `ops-access.txt` → second role `PowerPlantOpsRole`.
7. Switch Role → invoke Lambda `PowerPlantUnlock` with `{"password": "TechoWasHere99"}` → flag.

---

## 🧪 Practical Answers

- Total IAM users: **`6`**
- First role found: **`PowerPlantAuditRole`**
- Access code in `password.txt`: **`TechoWasHere99`**
- Second role (from `ops-access.txt`): **`PowerPlantOpsRole`**
- **Final Flag:** `THM{th3_f1n4l_sh0wd0wn}`

---

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | AWS Console → IAM → Users | Counted 6 IAM users |
| 2 | Expand `TempUserPolicy` | Identified `sts:AssumeRole` permission |
| 3 | `aws iam list-roles --query "Roles[*].RoleName" --output text` | Listed all IAM roles |
| 4 | `aws iam get-role --role-name THM-Invoke-Event` | Checked trust policy (EventBridge role, not target) |
| 5 | Console → Switch Role (`PowerPlantAuditRole`) | Assumed S3-read role |
| 6 | `aws s3 ls` | Found bucket `wareville-powerplant-vault-460742884384` |
| 7 | `aws s3 ls s3://wareville-powerplant-vault-460742884384/` | Listed objects: `password.txt`, `ops-access.txt`, `powerplant-status.txt`, `techo-notes.txt` |
| 8 | `aws s3 cp s3://.../password.txt .` | Downloaded password file |
| 9 | `cat password.txt` | `TechoWasHere99` |
| 10 | `aws s3 cp s3://.../ops-access.txt .` + `cat ops-access.txt` | `PowerPlantOpsRole` |
| 11 | Console → Switch Role (`PowerPlantOpsRole`) | Assumed Lambda-invoke role |
| 12 | AWS Lambda → `PowerPlantUnlock` → Test `{"password": "TechoWasHere99"}` | Final flag: `THM{th3_f1n4l_sh0wd0wn}` |

---

## 🛠️ Tools Used

- AWS Console (IAM, S3, Lambda, Switch Role)
- AWS CloudShell (`aws iam`, `aws sts`, `aws s3` CLI)

---

## 💡 Key Takeaways

- **Cloud identity is the new perimeter.**
- **Detection ideas (CloudTrail):**
  - `sts:AssumeRole` calls + unusual role-chaining patterns.
  - S3 `GetObject` / `ListBucket` on sensitive buckets.
  - Unexpected Lambda invocations & payload parameters.
  - Trust relationships allowing privilege escalation via role assumption.
- **Least privilege + trust boundary review** = critical IAM hygiene.

---

## 🔗 MITRE ATT&CK Mapping

- **T1078.004** — Valid Accounts: Cloud Accounts
- **T1526** — Cloud Service Discovery
- **T1530** — Data from Cloud Storage
- **T1071** — Application Layer Protocol (Lambda invocation)

---

## ✅ Progress Checklist

- [x] AoC Day 23 Completed (23/25)
- [x] Notes Documented
- [x] Commands & Steps Recorded
- [x] Daily Log Updated
- [ ] Git Push
