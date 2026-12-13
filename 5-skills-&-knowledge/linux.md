# Linux Knowledge Base

## Basic Commands

| Command | Purpose |
| --------- | --------- |
| `ls`, `cd`, `pwd` | Navigate |
| `cat`, `less`, `head`, `tail` | Read files |
| `find`, `grep` | Search |
| `chmod`, `chown` | Permissions |

## Important Directories

- `/etc` — config files
- `/var/log` — logs
- `/home` — user home
- `/bin`, `/usr/bin` — executables

## Log Analysis

- `/var/log/auth.log` — auth events
- `/var/log/syslog` — system logs
- `grep "Failed password" /var/log/auth.log` — find failed logons

## Piping Power

```bash
cat access.log | grep "404" | awk '{print $1}' | sort | uniq -c | sort -rn | head

- Combines filtering, extraction, counting, sorting — a classic SOC workflow
