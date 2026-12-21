# SQ3: Doctors Orders

**Category:** OSINT + Privilege Escalation
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

An OSINT and DICOM exploitation challenge leading to user and root flags on a medical imaging system.

## Key Concepts Learned

- OSINT against forum users and password patterns
- DICOM protocol enumeration
- AE Title discovery
- Command injection through DICOM tags
- `tar` wildcard injection for privilege escalation

## Practical Answers / Notes

- AE title: `CCPACS7QK2XM4RT9`
- User flag: `THM{th1s_institut1on_run5_sh3lls}`
- Root flag: `THM{d4shing_thr0ugh_th3_sh3ll}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | OSINT on CypherCreek forum | Identified `RidgeRunner_84`; password pattern `Cherrypie1991` |
| 2 | PeakBook login | Found DICOM console image; AE titles |
| 3 | `echoscu` DICOM connection + inject `InstitutionName` | Reverse shell |
| 4 | `cat /var/lib/orthanc/user.txt` | Read user flag |
| 5 | `tar` wildcard injection via cron | Copied root flag to readable location |
| 6 | Read copied `/root/root.txt` | Read root flag |

## Tools Used

- `echoscu`
- Browser
- Tar wildcard injection

## SOC Analyst Perspective (Key Takeaways)

Highlights risks in exposed medical protocols and cron wildcard misuse; SOC analysts should monitor DICOM traffic and suspicious service-account command execution.
