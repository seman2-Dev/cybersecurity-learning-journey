# Corridor (IDOR & Hashing)

**Category:** Web Security / Cryptography
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/corridor>

## Room Overview

A web security challenge where you navigate a series of virtual rooms by inspecting URL endpoints containing 32-character hexadecimal values, identifying them as MD5 hashes, and finding an unintended location through enumeration.

## Key Concepts Learned

* **Hash Recognition:** Identifying 32-character hexadecimal strings as MD5 hashes (e.g., `cfcd208495d565ef66e7dff9f98764da`).
* **Insecure Direct Object Reference (IDOR):** Understanding how predictable or hashed identifiers in URLs can be enumerated to access unauthorized locations.
* **Edge-Case Enumeration:** Going outside the standard sequential range (1–14) to the value `0` to uncover hidden endpoints.
* **Hashing vs. Security:** Realizing that hashing an ID (like MD5) does not provide true access control if the hash function is predictable and unprotected.

## Practical Answers / Notes

* **Flag:** `flag{2477ef02448ad9156661ac40a6b8862e}`
* **Methodology:**
    1. Examined the URLs as we moved through rooms `1`, `2`, `3`, etc., and noticed each endpoint used a 32-character hex string (MD5 hash of the room number).
    2. Reached room `14` and received a "Not Found" response.
    3. Generated the MD5 hash of `0` (`cfcd208495d565ef66e7dff9f98764da`) and inserted it into the URL.
    4. Accessed the hidden location containing the flag.

## Tools Used

* Web Browser (Developer Tools / View Source)
* MD5 Hash Generator / Linux Terminal (`md5sum`)

## SOC Analyst Perspective (Key Takeaways)

Broken Access Control (including IDOR) is consistently a top risk in the OWASP Top 10. SOC Analysts should monitor web server and WAF logs for abnormal parameter enumeration—such as requests for IDs or hashes outside expected ranges, or rapid sequential requests—which often indicates an attacker mapping hidden resources.
