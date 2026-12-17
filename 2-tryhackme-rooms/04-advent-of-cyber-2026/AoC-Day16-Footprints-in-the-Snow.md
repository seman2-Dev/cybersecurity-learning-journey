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
