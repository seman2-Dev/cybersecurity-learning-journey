# Sea Surfer

**Category:** Web / Boot2Root
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

A Boot2Root involving SSRF-to-LFI, WordPress credential cracking, theme editor RCE, tar wildcard injection, and SSH agent hijacking.

## Key Concepts Learned

- SSRF to LFI
- `wp-config.php` credential extraction
- Adminer/WordPress hash cracking
- Theme editor reverse shell
- `tar` wildcard injection
- `SSH_AUTH_SOCK` hijacking

## Practical Answers / Notes

- User flag: `THM{SSRFING_TO_LFI_TO_RCE}`
- Root flag: `THM{STEALING_SUDO_TOKENS}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Inspect `X-Backend-Server` header | Found `seasurfer.thm` hostname |
| 2 | SSRF to `internal.seasurfer.thm` and LFI `wp-config.php` | Extracted DB credentials |
| 3 | Adminer login and crack WordPress user `kyle` hash | Obtained `kyle` credentials |
| 4 | Theme editor reverse shell | Shell as `www-data` |
| 5 | `tar` wildcard injection | Escalated to `kyle`; read `user.txt` |
| 6 | Hijack root SSH agent via `SSH_AUTH_SOCK` | Root access; read `root.txt` |

## Tools Used

- Burp Suite
- Adminer
- WordPress theme editor
- SSH agent hijacking

## SOC Analyst Perspective (Key Takeaways)

Demonstrates SSRF/LFI chaining and sudo token theft; SOC should monitor internal SSRF requests, WordPress theme edits, and SSH agent socket abuse.
