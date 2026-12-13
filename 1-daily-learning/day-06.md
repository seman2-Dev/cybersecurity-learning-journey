# Daily Learning Log — Day 06

**Date:** 2026-12-08
**Platform:** TryHackMe
**Day:** Day 06

## Today's Activities

- **Room:** SOC Simulator — Scenario 01
- **Tasks Completed:** Full investigation scenario — phishing email triage
- **Learning Category:** SOC Simulation

## What I Learned

1. Structured **SOC investigation workflow**
2. How to use **SIEM-like interface** to search logs
3. Alert prioritization using severity
4. **Evidence collection** and documentation
5. Reporting format for escalations

## Tools & Technologies

- Splunk-like log interface (simulated)
- Email header viewer
- VirusTotal

## Practical Experience

**Scenario 01:** Multiple phishing alerts came in.

- Prioritized by severity
- Investigated each email header
- Identified 1 true positive (spoofed sender) among 4 false positives
- Documented findings in standard report
- Escalated to Tier 2 with evidence

Full report: [`04-simulations/soc-simulator/scenario-01/investigation-report.md`]

## Challenges Faced

- Distinguishing legitimate marketing emails from phishing.

## How I Solved Them

Checked SPF/DKIM pass/fail status and domain age via WHOIS.

## Key Takeaways

- Structure matters — follow a repeatable workflow.
- Documentation is as important as investigation.

## Further Learning

- Real Splunk queries
- MITRE ATT&CK mapping

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented

---
