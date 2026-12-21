# Top of the Stairs

**Category:** Linux Privilege Escalation / SOC  
**Date Completed:** `2026-12-22`  
**Room Link:** `https://tryhackme.com/room/privilegeescalation-aoc2026-2owxuuuvpt`

## Room Overview

A TryHackMe Advent of Cyber room focused on local privilege escalation on Linux. Starting from a low-privilege SSH foothold as `bandit-hunter`, the room walks through enumeration, identifying a vulnerable `sudo` version, exploiting CVE-2025-32463 via `--chroot`, and escalating to root.

## Key Concepts Learned

- Difference between a low-privilege foothold and full machine ownership.
- Vertical privilege escalation: moving from an ordinary user to root.
- Linux UID 0 / `root` as the all-powerful account.
- SUID mechanism and how SUID-root binaries can become escalation paths.
- Enumeration before exploitation: `id`, `sudo --version`, `sudo -l`.
- CVE-2025-32463: `sudo` `--chroot` / `-R` path-resolution-before-policy-check flaw.
- Malicious `nsswitch.conf` inside a fake root causing `sudo` to load an attacker-supplied shared object as root.
- Exploit chain: fake root directory → malicious `nsswitch.conf` → rogue shared object → `sudo -R woot woot` → root shell.
- Defense: patch `sudo` to `1.9.17p1`, apply least privilege, and monitor privileged component versions.

## Practical Answers / Notes

- **Task 1:** No answer needed. SSH foothold used: `ssh bandit-hunter@MACHINE_IP`. Room-provided password appeared in chat as `CatchMeIfYouCan`.
- **Task 2 answers:**
  - All-powerful Linux account with UID 0: `root`
  - Command abused by Baron Samedit: `sudo`
  - SUID runs with privileges of the file's: `owner`
  - Moving straight up to admin account: `vertical`
- **Task 3 answers:**
  - Installed sudo version: `1.9.15p5`
  - Sudo option abused by CVE-2025-32463: `-R` / `--chroot`
  - Malicious configuration filename: `nsswitch.conf`
  - Fixed sudo release: `1.9.17p1`
- **Task 4:** No answer needed. Ran exploit, confirmed root with `id`, read `/root/flag.txt`.
- **Flag value:** `[FILL FROM LAB]`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Start AttackBox | GUI action to launch the attacker machine. |
| 2 | Start Lab Machine | GUI action to boot the target machine. |
| 3 | `ssh bandit-hunter@MACHINE_IP` | Connected to Techo's relay box over SSH as `bandit-hunter`. |
| 4 | `ls -l /usr/bin/passwd` | Example SUID listing; showed `-rwsr-xr-x` and demonstrated the SUID bit. |
| 5 | `id` | Task 3 enumeration: showed `uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)`. |
| 6 | `sudo --version` | Revealed `Sudo version 1.9.15p5`, inside the vulnerable range for CVE-2025-32463. |
| 7 | `sudo -l` | Showed: `Sorry, user bandit-hunter may not run sudo on techo-relay.` |
| 8 | `sudo --help` | Suggested check to inspect the `-R` option and its long-form mapping. |
| 9 | `nano library.c` | Viewed the rogue shared object source. |
| 10 | `nano exploit.sh` | Viewed the exploit driver script. |
| 11 | `CTRL-X` | Exited `nano`. |
| 12 | `cd ~` | Changed to the home directory before running the exploit. |
| 13 | `./exploit.sh` | Ran the exploit; prompt changed to `root@techo-relay:/#`. |
| 14 | `sudo -R woot woot` | Trigger command described inside the exploit; pointed sudo's chroot resolution at the fake root. |
| 15 | `id` | Task 4 confirmation: showed `uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)`. |
| 16 | `cat /root/flag.txt` | Read the root-only flag. Value: `[FILL FROM LAB]`. |

## Tools Used

- SSH
- Linux CLI
- `sudo`
- `id`
- `nano`
- Bash
- `library.c` and `exploit.sh` room-provided exploit files

## SOC Analyst Perspective (Key Takeaways)

- SOC analysts should monitor for privilege escalation attempts involving unusual `sudo` usage, especially `sudo -R` / `--chroot`.
- Version awareness matters: a trusted system binary like `sudo` can be the escalation path if it is unpatched.
- Least privilege reduces blast radius: `bandit-hunter` was not in sudoers, but the vulnerable SUID-root `sudo` binary still allowed root access.
- Detection opportunities include unexpected root shell creation, suspicious `nsswitch.conf` changes, unusual shared object loading, and `sudo` execution by users with no sudo policy.
- Patch management and asset inventory are security controls, not just IT tasks: identifying vulnerable `sudo` versions is directly relevant to SOC vulnerability management.
