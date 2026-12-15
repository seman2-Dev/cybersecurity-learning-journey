# The Case: Seven Minutes on the Seine

**Category:** OSINT (Open-Source Intelligence)
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/thecasesevenminutesontheseine>

## Room Overview

An investigative scenario where you act as an analyst reconstructing a fictional heist at the Louvre Museum using only publicly available information.

## Key Concepts Learned

* **OSINT Gathering:** Using public sources, museum pages, and news reports to reconstruct events.
* **Vulnerability Chaining:** Finding exposed API endpoints (e.g., `/api/success-message`) to bypass intended validation.
* **CCTV Analysis:** Identifying weak credentials in public reports and manipulating date filters to access specific footage.

## Practical Answers / Notes

* **Flag 1 (API Bypass):** `THM{n1c3_h31st_r3s34rch}` (Found by navigating to the exposed API endpoint).
* **Flag 2 (CCTV Portal):** `THM{cctv_4ud1ts_4r3_fun}`.
* **Method:** Logged into the CCTV portal using the weak credentials `louvre:louvre`. Set the date filter to the heist date `19-10-2025` to reveal the flag.

## Tools Used

* Web Browser
* OSINT Techniques

## SOC Analyst Perspective (Key Takeaways)

Threat Intelligence (CTI) relies heavily on OSINT. SOC analysts use OSINT to track threat actors, understand vulnerabilities mentioned in public forums, and investigate potential data leaks. This room demonstrates how public information can be weaponized (like finding default creds).
