markdown

# Daily Learning Log — Day 10

**Date:** 2026-12-12
**Platform:** TryHackMe
**Day:** Day 10

## Today's Activities

- **Room:** Alert Triage Fundamentals
- **Tasks Completed:** Alert classification and prioritization
- **Learning Category:** SOC / Alert Triage

## What I Learned

1. **Alert Triage workflow**:
   - Receive → Validate → Investigate → Classify → Escalate/Close
2. **Severity levels**: Critical, High, Medium, Low, Info
3. **True Positive vs False Positive vs True Negative**
4. **MTTD** (Mean Time To Detect) and **MTTR** (Mean Time To Respond)
5. Playbook-driven investigation

## Tools & Technologies

- SIEM dashboard (simulated)
- MITRE ATT&CK
- JIRA-like ticketing

## Practical Experience

Triaged 10 incoming alerts:

- 6 False Positives (scheduled scans, admin activity)
- 3 True Positives (suspicious login, failed logon spike, malware hash match)
- 1 Needs escalation (lateral movement indicators)

Documented each with classification reasoning.

Full report: [`03-soc-investigations/alert-triage/case-003.md`]

## Challenges Faced

- Deciding between False Positive and True Positive quickly.

## How I Solved Them

Followed the "5-question triage framework":

1. Is it expected?
2. Does it match known patterns?
3. Is the source trusted?
4. What's the impact if real?
5. Can I verify quickly?

## Key Takeaways

- Triage is about **speed + accuracy**.
- False Positive reduction = better SOC health.

## Additional Work Today

**Repository Setup:**

- Created GitHub repository: `cybersecurity-learning-journey`
- Set up folder structure
- Wrote README, progress tracker, and templates
- Backfilled documentation for Days 01–09

## Further Learning

- SIEM query optimization
- Detection engineering basics

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented
- [x] Repository Initialized
- [x] Documentation Backfilled

---
