# Carpe Diem 1

**Category:** Web / Cryptography / Ransomware
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Recover ransomware-encrypted files by exploiting a web GraphQL issue and recovering a KeePass database password.

## Key Concepts Learned

- GraphQL exploitation
- KeePass database analysis
- Ransomware key recovery
- Time-sensitive incident response

## Practical Answers / Notes

- Flag 1: `THM{So_Far_So_Good_So_What}`
- Flag 2: `THM{You_Found_TheFLag_Well_Done!}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Exploit GraphQL endpoint | Retrieved Flag 1 |
| 2 | Analyze `Database.kdbx` KeePass database | Recovered Flag 2/password |

## Tools Used

- GraphQL client
- KeePass tools

## SOC Analyst Perspective (Key Takeaways)

Shows ransomware response and credential recovery; SOC analysts must handle encrypted artifacts and time-sensitive key recovery.
