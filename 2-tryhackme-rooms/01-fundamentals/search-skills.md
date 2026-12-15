# Search Skills

**Category:** OSINT / Research
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/searchskills>

## Room Overview

A foundational room teaching how to use the internet efficiently for cybersecurity research, utilizing specialized search engines, databases, and command-line tools.

## Key Concepts Learned

* **Shodan/Internet Scanning:** Using search engines to find internet-connected devices and their associated domains.
* **Threat Intelligence Platforms:** Querying VirusTotal to determine if a file hash is malicious.
* **Vulnerability Databases:** Navigating the NVD (National Vulnerability Database) to understand CVSS scores and CVE details.
* **GitHub Reconnaissance:** Searching GitHub for Proof of Concept (PoC) exploits.
* **Manual Pages:** Using `man` in Linux to understand command syntax and options.

## Practical Answers / Notes

* Used a Shodan simulation to find the domain associated with IP `185.243.115.47` (`tryhackme.thm`).
* Used VirusTotal to check `payment_payload.exe` (detected by `52` vendors).
* Looked up a CVE and found its CVSS score (`10`).
* Used the `nc` command as demonstrated in the manual (`nc host.example.com 42`).
* Found a GitHub PoC script named `log_injection_poc.py`.
* Identified the `+` character as the marker for discovered URLs in `dirb` output.

## Tools Used

* Shodan (Simulated)
* VirusTotal (Simulated)
* GitHub
* `man` (Linux manual)
* `dirb`

## SOC Analyst Perspective (Key Takeaways)

A SOC analyst spends a significant amount of time researching. Whether it's investigating a suspicious file hash on VirusTotal, looking up a CVE to understand the risk to the organization, or finding a PoC to understand how an exploit works, efficient search skills are non-negotiable.
