# Beach Bar

**Category:** Boot2Root / Web
**Date Completed:** 2026-12-27
**Room Link:** [FILL FROM LAB]

## Room Overview

Hacker Holidays 2026 (Day 5) Boot2Root involving a beach bar jukebox web app with hardcoded DJ credentials, unsafe YAML deserialization for RCE, and credential reuse for root escalation.

## Key Concepts Learned

- Source-code/HTML comment credential discovery
- Unsafe YAML deserialization (PyYAML `!!python/object/apply`)
- Reverse shell via web playlist import
- Process argument inspection (`ps aux`) for plaintext credentials
- Credential reuse for root access

## Practical Answers / Notes

- Credentials found in `/login` HTML comments: `dj:dj`
- User flag: `THM{y4ml_pl4yl1st_pwns_th3_b34ch}`
- Root flag: `THM{cr3d3nt14l_r3us3_4t_th3_b34ch_b4r}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | View `/login` page source / HTML comments | Found `dj:dj` credentials |
| 2 | Upload malicious YAML playlist via Import feature | Triggered unsafe PyYAML deserialization -> reverse shell as `bartender` |
| 3 | `cat /home/bartender/user.txt` | Read user flag `THM{y4ml_pl4yl1st_pwns_th3_b34ch}` |
| 4 | `ps aux` | Found `jukeboxd` running as `root` with plaintext password `SunsetSpritz2024!` in arguments |
| 5 | `su root` with `SunsetSpritz2024!` | Escalated to root |
| 6 | `cat /root/root.txt` | Read root flag `THM{cr3d3nt14l_r3us3_4t_th3_b34ch_b4r}` |

## Tools Used

- Web browser
- YAML payload crafting
- Netcat
- Linux CLI (`ps`, `su`, `cat`)

## SOC Analyst Perspective (Key Takeaways)

Unsafe deserialization and credentials exposed in process command lines are critical alerts. SOC analysts should monitor unexpected shell spawns from web services and inspect process trees/arguments during incident response.
