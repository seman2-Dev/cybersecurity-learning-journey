# Daily Learning Log — Day 05

**Date:** 2026-12-07
**Platform:** TryHackMe
**Day:** Day 05

## Today's Activities

- **Room:** Phishing Emails in Action
- **Tasks Completed:** Practical phishing analysis exercises
- **Learning Category:** Phishing Investigation

## What I Learned

1. Types of phishing: **Spear phishing, Whaling, Vishing, Smishing**
2. Common phishing indicators:
   - Urgency/pressure language
   - Generic greetings ("Dear Customer")
   - Lookalike domains (`paypa1.com`, `rnicrosoft.com`)
   - Suspicious attachments (.exe, .scr, macro-enabled .docm)
3. **URL analysis** — typosquatting, homograph attacks
4. Investigating attachments safely (sandbox, hash lookup)

## Tools & Technologies

- CyberChef (URL decoding, base64)
- VirusTotal (hash lookup)
- URLScan.io
- Any.Run (sandbox intro)

## Practical Experience

Analyzed 3 phishing emails:

1. Fake PayPal login page → `paypa1-secure[.]com` (typosquatting)
2. Invoice attachment `.docm` → macro-enabled malware
3. CEO impersonation → urgent wire transfer request (BEC)

Classified each with confidence level and recommended actions.

## Challenges Faced

- Extracting URLs hidden behind redirects.

## How I Solved Them

Used CyberChef's "URL Decode" and "Extract URLs" recipes.

## Key Takeaways

- Never trust urgency alone — verify sender through second channel.
- CyberChef is a SOC analyst's Swiss Army knife.

## Further Learning

- BEC (Business Email Compromise) playbook
- Malware sandbox reports

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented

---
