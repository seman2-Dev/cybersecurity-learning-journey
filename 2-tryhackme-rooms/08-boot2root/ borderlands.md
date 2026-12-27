# Borderlands

**Category:** Network Pivoting / Boot2Root
**Date Completed:** 2026-12-27
**Room Link:** [FILL FROM LAB]

## Room Overview

A hard multi-host network penetration challenge (created by Context Information Security for HackBack2) requiring perimeter compromise, internal pivoting, API key extraction from an APK and `.git` repository, and traffic interception over UDP/TCP.

## Key Concepts Learned

- Perimeter host enumeration and web app compromise
- Android APK reverse engineering (`apktool`, `strings.xml`)
- `.git` repository dumping (`GitHack`) and commit history secrets
- SQL injection to shell and `/var/www` flag retrieval
- Network pivoting to `router1` and port scanning
- BGP hijacking / route manipulation to intercept `flag_server` to `flag_client` traffic (UDP & TCP)

## Practical Answers / Notes

- API key (`AND*`): `ANDVOWLDLAS5Q8OQZ2tuIPGcOu2mXk`
- API key (`WEB*`): `WEBLhvOJAH8d50Z4y5G5g4McG1GMGD`
- API key (`GIT*`): `GITtFi80llzs4TxqMWtCotiTZpf0HC`
- Webapp flag (`/var/www`): `{FLAG:Webapp:48a5f4bfef44c8e9b34b926051ad35a6}`
- Router1 flag (`/root/`): `{FLAG:Router1:c877f00ce2b886446395150589166dcd}`
- UDP flag: `{FLAG:UDP:3bb271d020df6cbe599a46d20e9fcb3c}`
- TCP flag: `{FLAG:TCP:8fb04648d6b2bd40af6581942fcf483e}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Download and reverse `mobile-app-prototype.apk` with `apktool` | Extracted `AND*` API key from `strings.xml` (`encrypted_api_key`) |
| 2 | Dump `/.git` with `GitHack` and inspect `home.php` | Extracted `WEB*` API key |
| 3 | Inspect Git commit diff (`b2f776a`) | Extracted `GIT*` API key |
| 4 | SQL injection on web app host -> shell | Read `/var/www/flag.txt` (`{FLAG:Webapp:...}`) |
| 5 | Pivot to `router1` (custom Python port scan) | Accessed `/root/` and read `{FLAG:Router1:...}` |
| 6 | BGP hijacking / route injection to intercept `flag_server` <-> `flag_client` | Captured `{FLAG:UDP:...}` and `{FLAG:TCP:...}` |

## Tools Used

- `apktool`
- `GitHack`
- SQLMap / manual SQLi
- Python / Nmap
- Network routing / BGP tools

## SOC Analyst Perspective (Key Takeaways)

Highlights supply-chain/mobile APK secret leakage, exposed `.git` directories, and multi-hop pivoting. SOC analysts should correlate perimeter web anomalies with internal lateral movement and unexpected routing/BGP changes.

