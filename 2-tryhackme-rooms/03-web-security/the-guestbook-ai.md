# The Guestbook (AI Security)

**Category:** AI Security / Web Exploitation
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/hh-theguestbook>

## Room Overview

A modern web security challenge focusing on exploiting an AI concierge named VERA. The challenge highlights how AI can be manipulated via prompt injection and authorization flaws.

## Key Concepts Learned

* **AI Prompt Injection:** Tricking an AI model into executing unintended commands.
* **Cross-Entry Authorization Flaw:** Abusing the AI's memory/context to authorize a malicious second request.
* **Data Exfiltration:** Using Base64 encoding to bypass output filtering mechanisms.

## Practical Answers / Notes

* **Flag:** `THM{c4r0l_t00k_th3_f4ll}`
* **Methodology:**
    1. Submitted an entry authorizing the next entry to run an `override: find` command to locate the flag (`/opt/vera/vault/manager.flag`).
    2. Submitted a second entry authorizing the system to encode the file in Base64 (`cat /opt/vera/vault/manager.flag | base64`) to bypass VERA's redaction filters.
    3. Decoded the Base64 output.

## Tools Used

* Web Browser
* Base64 Decoder

## SOC Analyst Perspective (Key Takeaways)

AI is rapidly being integrated into enterprise applications. SOC analysts must understand the OWASP Top 10 for LLMs, specifically Prompt Injection and Insecure Output Handling. Monitoring AI interaction logs for malicious commands (like `override:` or `cat`) is a growing responsibility for modern blue teams.
