# Cupid's Vault

**Category:** Web Security
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/lafb2026e9>

## Room Overview

A web security challenge involving the discovery of a hidden directory and sensitive information left exposed on a server.

## Key Concepts Learned

* **Robots.txt Analysis:** Understanding how `robots.txt` files dictate web crawler behavior but can also inadvertently point attackers to hidden directories.
* **Directory Enumeration:** Finding administrative panels or vaults that are not linked in the main navigation.
* **Credential Discovery:** Extracting hardcoded credentials or passwords from publicly accessible files.

## Practical Answers / Notes

* Navigated to `/robots.txt` on the target server.
* Discovered the disallowed directory: `/cupids_secret_vault/`.
* Found the password `cupid_arrow_2026!!!` referenced in the directory structure.
* Logged into the administrator panel using the credentials.
* **Flag:** `THM{l0v3_is_in_th3_r0b0ts_txt}`

## Tools Used

* Web Browser

## SOC Analyst Perspective (Key Takeaways)

Misconfigurations are a leading cause of data breaches. Checking `robots.txt` is a basic but essential step in web enumeration. SOC analysts should monitor web server logs for automated scanners hitting `robots.txt` or attempting to access disallowed directories, which often indicates a reconnaissance phase.
