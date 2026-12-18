# 🎄 Advent of Cyber 2026 — Day 16: Footprints in the Snow

**Category:** Linux Log Analysis / SSH Brute-Force / Incident Detection
**Difficulty:** Medium
**Date Completed:** December 16, 2026
**Time Spent:** ~60 mins
**Room Link:** [TryHackMe - Footprints in the Snow](https://tryhackme.com/room/footprintsinthesnow)

---

## 🎯 Room Overview

The GET Bandits targeted a forgotten server connected to Wareville's network using SSH brute-force. McSkidy's SOC team noticed hundreds of failed logins before the host was compromised. My task was to connect to the compromised Linux server, investigate `/var/log/auth.log.1`, identify the attacker's IP, determine which accounts were targeted, and find when the password was cracked.

---

## 🛠️ Commands & Steps Used

| # | Command | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `ssh analyst@MACHINE_IP` (Password: `Analyst123!`) | Connect to compromised host |
| 2 | `id` | UID = `1002` |
| 3 | `cat /var/log/auth.log.1` | Read rotated SSH auth log |
| 4 | `grep "Failed password" /var/log/auth.log.1` | Find failed login attempts |
| 5 | `grep "Accepted password" /var/log/auth.log.1` | Find successful login(s) |
| 6 | `grep "Failed password" /var/log/auth.log.1 \| grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' \| sort \| uniq -c \| sort -rn` | Attacker IP = `192.168.130.54` |
| 7 | `grep "Failed password" /var/log/auth.log.1 \| grep -oP 'for (invalid user )?\K[^ ]+' \| sort -u` | Targeted users: `it-admin`, `it-backup`, `it-support` |
| 8 | `grep "invalid user" /var/log/auth.log.1` + `cut -d: -f1 /etc/passwd` | Existing account = `it-support` |
| 9 | `grep "Accepted password for it-support" /var/log/auth.log.1 \| head -1` | First cracked time = `2026-07-28 10:27:29` |

**Attacker-side reference (Hydra):**

```bash
hydra -l it-backup -P passwords.txt ssh://192.168.130.54
```

## 🧠 Key Concepts Learned

### 1. How SSH Authentication Works

- SSH (Secure Shell) allows remote encrypted login over a network.
- Standard login flow: Connection → Username → Password → Verification → Remote shell.
- Command: `ssh username@server_ip`
- Key-based auth: `ssh -i id_rsa.pem username@server_ip` (stronger than passwords, not easily brute-forced).

### 2. Why Attackers Target SSH

- Successful SSH login gives a real shell on the system.
- Attackers use automated tools to test common/weak passwords.

### 3. SSH Brute-Force with Hydra

- Manual guessing is slow; attackers automate with **Hydra**.
- Syntax:

  ```bash
  hydra -l username -P passwords.txt ssh://server_ip
