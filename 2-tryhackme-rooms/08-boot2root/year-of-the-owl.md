# Year of the Owl

**Category:** Boot2Root / Windows
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

A Windows Boot2Root involving SNMP enumeration, WinRM access, and privilege escalation via backup SAM/SYSTEM hives.

## Key Concepts Learned

- SNMP community string enumeration
- WinRM/SMB password spraying
- Recycle Bin forensic artifacts
- `impacket-secretsdump`
- Pass-the-Hash

## Practical Answers / Notes

- User flag: `THM{Y2I0NDJjODY2NTc2YmI2Y2U4M2IwZTBl}`
- Admin flag: `THM{YWFjZTM1MjFiZmRiODgyY2UwYzZlZWM2}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | SNMP enumeration with community string `openview` | Discovered user `jareth` |
| 2 | Password spray with `rockyou.txt` | Found password `sarah` |
| 3 | `evil-winrm` login as `jareth` | Read `user.txt` |
| 4 | Extract `sam.bak` and `system.bak` from Recycle Bin | Obtained local Administrator hash |
| 5 | `impacket-secretsdump` | Extracted Administrator NTLM hash |
| 6 | Pass-the-Hash with `evil-winrm` | Read `admin.txt` |

## Tools Used

- SNMP tools
- evil-winrm
- impacket-secretsdump

## SOC Analyst Perspective (Key Takeaways)

Highlights SNMP information leakage and backup hive exposure; SOC should monitor SNMP queries, WinRM logins, and secretsdump-style activity.
