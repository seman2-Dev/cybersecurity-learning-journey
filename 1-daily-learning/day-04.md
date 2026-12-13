# Daily Learning Log — Day 04

**Date:** 2026-12-06
**Platform:** TryHackMe
**Day:** Day 04

## Today's Activities

- **Room:** SOC Simulator — Introduction to Phishing
- **Tasks Completed:** Full SOC simulation walkthrough
- **Learning Category:** SOC / Phishing

## What I Learned

1. What a **SOC (Security Operations Center)** does
2. **Tier 1 analyst role** — alert triage, escalation
3. Phishing basics — how phishing emails arrive
4. **Email header analysis** basics:
   - `From`, `Reply-To`, `Return-Path` (spoofing indicators)
   - SPF, DKIM, DMARC
5. Triage workflow: Alert → Analyze → Classify → Escalate/Close

## Tools & Technologies

- MxToolbox (header analysis)
- VirusTotal
- CyberChef

## Practical Experience

Analyzed a sample phishing email:

- Extracted sender IP from headers
- Checked SPF/DKIM results
- Identified mismatched From/Reply-To
- Found suspicious link redirected to non-legitimate domain
- Classified as **Phishing — True Positive**

## Challenges Faced

- SPF/DKIM/DMARC confusion.

## How I Solved Them

Watched a 10-min YouTube explanation on email authentication and practiced with MxToolbox.

## Key Takeaways

- Header analysis is the most powerful triage skill for phishing.
- Always check Reply-To vs From.

## Further Learning

- DMARC policy deep dive
- Phishing playbook in real SOC

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented

---
