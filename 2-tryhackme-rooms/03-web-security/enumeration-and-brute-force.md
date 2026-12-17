# Enumeration & Brute Force

**Category:** Web Security, Authentication, Enumeration
**Date Completed:** 2026-12-17
**Room Link:** <https://tryhackme.com/room/enumerationbruteforce>

## Room Overview

This room covers how attackers enumerate authentication mechanisms (such as login forms and directory structures) and perform brute-force attacks against weak credentials, while highlighting defensive measures like rate limiting and account lockout policies.

## Key Concepts Learned

- Understanding authentication workflows and identifying enumeration vectors (error messages, HTTP status codes, response timing differences).
- Username enumeration vs. password brute-forcing.
- Automated credential attacks using wordlists and custom scripts.
- Mitigation techniques: strong password policies, MFA, rate limiting, CAPTCHA, and account lockout thresholds.
- Inspecting HTTP requests/responses to distinguish valid vs. invalid users.

## Practical Answers / Notes

*(Note: Room tab was observed during our session; update with exact task answers upon full completion.)*

- Set up the virtual environment (AttackBox and target lab machine).
- Inspected login endpoints to identify differences in server responses for valid vs. invalid usernames.
- Analyzed how brute-force tools handle sessions, CSRF tokens, and rate limits.
- Documented remediation strategies against automated credential stuffing and brute-force attacks.

## Tools Used

- TryHackMe AttackBox
- Burp Suite
- Browser Developer Tools
- Wordlists (SecLists / rockyou)
- Brute-force / Enumeration tools (e.g., Hydra, ffuf, or custom Python scripts)

## SOC Analyst Perspective (Key Takeaways)

Credential attacks generate distinct telemetry in web server and authentication logs (e.g., spikes in HTTP 401/403 responses, high-frequency POST requests to `/login`, multiple usernames from a single IP). A SOC Analyst must tune SIEM correlation rules to detect distributed brute-force attempts, identify account enumeration patterns, and trigger automated blocking or MFA enforcement before credentials are compromised.
