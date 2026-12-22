# Year of the Fox

**Category:** Boot2Root / Web
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

A Boot2Root involving command injection in `search.php`, internal SSH port forwarding, and PATH hijacking for root.

## Key Concepts Learned

- Command injection
- Internal port forwarding
- Password cracking
- Sudo misconfiguration
- PATH hijacking via `shutdown`/`poweroff`

## Practical Answers / Notes

- Web flag: `THM{Nzg2ZWQwYWUwN2UwOTU3NDY5ZjVmYTYw}`
- User flag: `THM{Njg3NWZhNDBjMmNlMzNkMGZmMDBhYjhk}`
- Root flag: `THM{ODM3NTdkMDljYmM4ZjdhZWFhY2VjY2Fk}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Exploit command injection in `search.php` | Shell as `www-data`; read `/var/www/web-flag.txt` |
| 2 | Port forward internal SSH `127.0.0.1:22` | Accessed SSH |
| 3 | Crack `fox` password (`qwertyuiop`) | Logged in as `fox`; read `user-flag.txt` |
| 4 | Abuse `sudo /usr/sbin/shutdown` and malicious `poweroff` in `/tmp` via `PATH` | Root shell; read root flag |

## Tools Used

- Web browser
- SSH
- Port forwarding
- Password cracker

## SOC Analyst Perspective (Key Takeaways)

Shows how command injection plus sudo PATH issues escalate to root; SOC should monitor web command injection and abnormal `poweroff` execution.
