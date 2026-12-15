# Snow Trail

**Category:** Digital Forensics & Incident Response (DFIR)
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/snowtrail>

## Room Overview

This room simulates an incident response scenario where a breached computer is discovered in a meeting room. The goal is to safely extract evidence without altering the compromised machine.

## Key Concepts Learned

* **Evidence Preservation:** Understanding why a compromised machine shouldn't be rebooted or moved.
* **Forensic Tools:** Using a portable, battery-powered machine to mount and analyze the damaged computer's drive.
* **File Recovery:** Searching for specific artifacts (like alias files) within a damaged OS.

## Practical Answers / Notes

* **Objective:** Connect a portable computer to the damaged machine to search for the hacker's alias.
* **Action Taken:** Used a portable laptop to access the compromised drive and located `evidence_alias.txt`.
* **Finding:** The hacker's alias was identified as `GBies`.

## Tools Used

* Portable OS / Live USB
* SSD Recovery Tools

## SOC Analyst Perspective (Key Takeaways)

In a real SOC environment, initial triage and evidence preservation are critical. This room highlights the importance of using write-blockers and live forensic tools to avoid destroying volatile data (like RAM) or modifying file timestamps. Understanding how to safely extract data from a compromised endpoint is a foundational DFIR skill.
