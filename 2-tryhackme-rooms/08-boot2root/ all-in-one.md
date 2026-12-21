# All in One

**Category:** Boot2Root / Privilege Escalation
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A Boot2Root room with multiple intended and unintended paths to user and root access.

## Key Concepts Learned

- WordPress enumeration and plugin vulnerability discovery
- Local File Inclusion to read `wp-config.php`
- Reverse shell via theme editor
- Cron job privilege escalation
- Base64-encoded flags

## Practical Answers / Notes

- User flag: `THM{49jg666alb5e76shrusn49jg666alb5e76shrusn}`
- Root flag: `THM{uem2wigbuem2wigb68sn2j1ospi868sn2j1ospi8}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `gobuster/dirb` directory enumeration | Found `/wordpress` |
| 2 | `wpscan` enumeration | Enumerated plugins/users |
| 3 | `nc` listener + `404.php` PHP reverse shell | Obtained shell |
| 4 | `cat /home/elyana/user.txt` | Read Base64 user flag |
| 5 | `echo "VEhNezQ5amc2NjZhbGI1ZTc2c2hydXNuNDlqZzY2NmFsYjVlNzZzaHJ1c259" \| base64 -d` | Decoded user flag |
| 6 | `cat /etc/crontab` | Found root cron job |
| 7 | `cat /root/root.txt` | Read Base64 root flag |
| 8 | `cat /root/root.txt \| base64 -d` | Decoded root flag |

## Tools Used

- gobuster/dirb
- wpscan
- Netcat
- Base64

## SOC Analyst Perspective (Key Takeaways)

Shows how weak web configuration and writable cron jobs lead to full compromise; useful for understanding post-exploitation and privilege escalation indicators.
