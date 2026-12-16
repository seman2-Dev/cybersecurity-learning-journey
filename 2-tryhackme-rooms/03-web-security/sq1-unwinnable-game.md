# SQ1: The Unwinnable Game

**Category:** Application Security / Logic Flaws
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/sq1-the-unwinnable-game>

## Room Overview

A challenge focusing on client-side trust and logic flaws, demonstrating why you should never trust a client-side scoreboard or validation mechanism.

## Key Concepts Learned

* **Client-Side Trust:** Exploiting applications that rely on the user's browser to validate game state or scores.
* **Relay Vulnerabilities:** Understanding how internal relays can be manipulated.
* **Source Code Review:** Digging through comments and raw data to find hardcoded secrets.

## Practical Answers / Notes

* **Flag 1:** `THM{never_trust_a_client_side_scoreboard}`
* **Flag 2:** `THM{relay_was_the_weakest_link}`
* **Flag 3:** `THM{the_key_was_hiding_in_the_comments}`
* **Flag 4:** `THM{same_recipe_every_time}`
* **Flag 5:** `THM{the_yeti_trusted_too_soon}`
* *(Note: Ensure you wait a few seconds between submissions to avoid rate-limiting).*

## Tools Used

* Web Browser (Developer Tools)

## SOC Analyst Perspective (Key Takeaways)

This highlights the importance of Server-Side Request Forgery (SSRF) and Logic Flaws. As an analyst, if you see a user achieving an impossible score or accessing restricted resources, you should investigate the HTTP requests to see if they are manipulating parameters that the server blindly trusts.
