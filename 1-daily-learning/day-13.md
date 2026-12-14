# Daily Learning Log — Day 13

**Date:** 2026-12-13
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 13

## Today's Activities

- **Room:** Neighbourhood Watch (AoC Day 13 - SOC Fundamentals)
- **Tasks Completed:** Completed all 5 checkpoints (Events, Alert Queue, Blackout, Hand-off).
- **Learning Category:** SOC / SIEM / Incident Response

## What I Learned

1. **Data Hierarchy:** Differentiating between an Event, a Log, an Alert, and an Incident.
2. **SIEM Basics:** How Host and Network logs are collected and correlated to generate alerts.
3. **Triage Logic:** How to close a False Positive (using maintenance schedules) and how to escalate a True Positive.
4. **Timeline Analysis:** Reading event timelines chronologically to spot anomalies (e.g., an unapproved IP connection right before a system crash).
5. **Evidence Pinning:** Identifying which specific log entries prove that an alert is worth investigating.

## Practical Experience

I handled two scenarios in the "Wareville Watch" SIEM interface:

- **Generator Alert (08:05):** Cross-referenced with the maintenance schedule. Identified as Expected Activity and closed it with a valid reason.
- **Grid Controller Blackout (08:15):** Analyzed the timeline. Spotted a connection to an unapproved IP (`10.10.24.19`) that repeated 3 times before the heartbeat stopped. I pinned these two events as evidence and escalated the case for further investigation without jumping to the conclusion that it was a confirmed attack.

## Challenges Faced

- Deciding whether to declare a "Confirmed Attack" or just "Escalate for Investigation" based on limited logs.

## How I Solved Them

- Applied the SOC rule: An alert is a question, not a verdict. Without proof of *who* and *how*, it must be escalated as a lead.

## Key Takeaways

- **Context is king:** Always check approved destinations and maintenance schedules before escalating.
- **Facts over assumptions:** A hand-off report should state what happened (unapproved IP, lost heartbeat), not who did it.

## 📂 Related Documentation

- 🔗 [Full Room Documentation: Neighbourhood Watch (Day 13)](../../02-tryhackme-rooms/Neighbourhood-Watch-AoC-Day13.md)

## Progress

- [x] Room Completed
- [x] Flag Captured
- [x] Notes Updated
- [x] Practical Work Documented
