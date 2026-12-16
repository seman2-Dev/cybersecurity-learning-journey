# Wareville Inbox Phishing Analysis (Advent of Cyber SOC)

**Category:** SOC, Phishing Analysis, Email Security
**Date Completed:** December 4, 2026
**Room Link:** <https://tryhackme.com/room/phishing-soc2026-o2380uhfet>

## Room Overview

This room focuses on triaging suspicious emails within the Wareville inbox by identifying deceptive domain techniques, masked hyperlinks, and social engineering red flags. Analysts must correctly classify phishing indicators, clear the pass threshold, and retrieve the final flag.

## Key Concepts Learned

- **Link Previewing:** Hovering over a hyperlink on a desktop (or long-pressing on mobile) reveals the true destination URL in the browser status bar without clicking it.
- **Lookalike / Homoglyph Domains:** Attackers register domains that visually resemble legitimate ones at a glance, such as swapping a lowercase `l` for a capital `I`, adding words (`wareville-hr.thm`), or dropping letters (`warevile.thm`).
- **Sender Display Name Spoofing:** The visible display name (e.g., `TBFC HR`) can be completely different from the actual underlying email address domain.
- **Masked Links:** Visible anchor text or button labels (e.g., "Confirm my holiday") do not necessarily match the actual destination URL.
- **Social Engineering Indicators:**
  - *Urgency and pressure:* Demanding immediate action to avoid losing benefits or pay.
  - *Generic greetings:* Using "Dear Customer" instead of a personalized name.
  - *AI-generated phishing:* Flawless grammar and spelling are no longer reliable indicators of a safe email.
- **Second-Channel / Out-of-Band Verification:** Confirming unexpected, urgent requests through a separate, already trusted route (e.g., calling a known phone number rather than using contact details inside the suspicious message).

## Practical Answers / Notes

- **Q1: On a desktop, what action lets you preview a link's true destination without clicking it?**
  - **Answer:** `hover`
- **Q2: An email's display name reads TBFC HR, but the real address ends in `@wareville.thm` with a capital I (`I`) where the lowercase l (`l`) should be used instead. What kind of deceptive domain is this?**
  - **Answer:** `lookalike domains`
- **Q3: You get an unexpected, urgent request that claims to be from your employer. Before acting, you should confirm it through a separate, known-good route. What is this route called?**
  - **Answer:** `second channel`
- **Q4: What is the flag the Wareville inbox reveals once you clear the pass threshold?**
  - **Answer:** `THM{wareville_mcskidy_last_line_of_defense}`

## Tools Used

- TryHackMe Wareville Web Mail Triage Interface
- Browser Link Preview / Hover Inspector
- Email Address & Domain Analyzer

## SOC Analyst Perspective (Key Takeaways)

Phishing triage is a core daily responsibility for a Tier 1 SOC Analyst. This room reinforces that analysts must never trust display names, anchor text, or clean formatting. In a real-world SOC, analysts inspect raw email headers, verify true destination domains before blocking or detonating URLs, and advise users to confirm urgent requests via out-of-band communication (second channel).

---
**Repository Folder:** `02-soc-and-blue-team`
