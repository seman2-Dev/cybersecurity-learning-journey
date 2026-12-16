# Brute-Forcing the Wareville Gazette

**Category:** Web Application Security / Enumeration
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/adventofcyber2026> (Advent of Cyber)

## Room Overview

This room introduces web directory enumeration using automated tools to discover hidden files and admin panels not linked publicly on a website.

## Key Concepts Learned

* **Directory Brute-Forcing:** Using wordlists to guess directory and file names.
* **Gobuster:** The industry-standard tool used to perform this automated enumeration.
* **Information Disclosure:** Finding sensitive files (like `config.env`) left in web directories.

## Practical Answers / Notes

* **Q:** What is the path of the hidden admin panel? **A:** `/admin` (Found using Gobuster).
* **Q:** Admin password disclosed in `config.env`? **A:** `Gazette2026!`
* **Flag:** `THM{WEBSITE_HACKED001}` (Found by logging into the `/admin` panel with the discovered credentials).

## Tools Used

* Gobuster
* Web Browser

## SOC Analyst Perspective (Key Takeaways)

Web enumeration generates a massive amount of HTTP 404 (Not Found) errors in web server logs. SOC analysts must be able to differentiate between normal web traffic and automated enumeration tools (like Gobuster or Dirbuster). Spikes in 404 errors from a single IP are a primary detection indicator for this type of attack.

