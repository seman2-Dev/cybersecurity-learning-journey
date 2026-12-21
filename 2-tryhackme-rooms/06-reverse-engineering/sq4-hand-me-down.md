# SQ4: Hand-Me-Down

**Category:** Windows Reverse Engineering
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A Windows reverse engineering and privilege escalation challenge involving a monitoring agent with a SYSTEM handle leak.

## Key Concepts Learned

- Windows debugging and support mode
- Handle duplication
- `DuplicateHandle` and `CreateRemoteThread`
- SYSTEM privilege escalation via leaked handles

## Practical Answers / Notes

- User flag / licence key: `THM{cr4sh_dump5_n3v3r_f0rg3t}`
- Root flag: `THM{4_d00r_k3pt_0p3n_f0r_y}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Create `C:\ProgramData\Timberline Systems\Device Health\logs\TDHADEBUG.log` | Enabled support mode |
| 2 | Inspect `TimberlineHealthTray.exe` handle | Found SYSTEM process handle |
| 3 | `DuplicateHandle` + `CreateRemoteThread` | Escalated to SYSTEM |
| 4 | `cmd.exe /c type C:\Users\Administrator\Desktop\flag.txt` | Read root flag |

## Tools Used

- Sysinternals
- System Informer
- Debugging Tools for Windows

## SOC Analyst Perspective (Key Takeaways)

Demonstrates how legitimate monitoring software can become a privilege escalation vector; SOC should monitor handle duplication and suspicious remote thread creation.
