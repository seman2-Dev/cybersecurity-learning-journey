# Dreaming

**Category:** CTF / Boot-to-Root
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/dreaming>

## Room Overview

A capture-the-flag (CTF) style room requiring exploitation and privilege escalation on a Linux target.

## Key Concepts Learned

* **Enumeration:** Identifying services and web directories.
* **Privilege Escalation:** Escalating from a standard user to root.
* **Flag Hunting:** Locating the Lucien, Death, and Morpheus flags across the file system.

## Practical Answers / Notes

* **Lucien Flag:** `THM{TH3_L1BR4R14N}`
* **Death Flag:** `THM{1M_TH3R3_4_TH3M}`
* **Morpheus Flag:** `THM{DR34MS_5H4P3_TH3_W0RLD}`

## Tools Used

* Nmap
* Gobuster
* Web Browser
* Linux Terminal

## SOC Analyst Perspective (Key Takeaways)

While SOC analysts don't always perform exploitation, understanding *how* an attacker achieves privilege escalation (e.g., misconfigured sudoers, SUID binaries) allows defenders to harden systems and recognize the forensic artifacts left behind during a breach.
