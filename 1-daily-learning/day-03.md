# Daily Learning Log — Day 03

**Date:** 2026-12-05
**Platform:** TryHackMe
**Day:** Day 03

## Today's Activities

- **Room:** Windows Fundamentals Part 1
- **Tasks Completed:** Windows architecture, NTFS, permissions, registry, Event Viewer
- **Learning Category:** Windows Security

## What I Learned

1. Windows file system (NTFS) and permission model
2. Windows Registry basics (`HKLM`, `HKCU`)
3. **Event Viewer** — important log categories
4. Key Windows Event IDs:
   - **4624** — Successful logon
   - **4625** — Failed logon
   - **4688** — Process creation
   - **4720** — User account created
5. Services and processes overview

## Tools & Technologies

- Windows Event Viewer
- `net user`, `net localgroup`, `tasklist`, `taskkill`

## Practical Experience

Opened Event Viewer and filtered Security logs by Event ID 4624 and 4625. Identified successful vs failed logon attempts.

## Challenges Faced

- Too many Event IDs to remember.

## How I Solved Them

Created a cheatsheet with the top 10 Event IDs used in SOC work.

## Key Takeaways

- Event IDs are crucial for SOC investigations.
- Failed logons (4625) repeated = possible brute force.

## Further Learning

- Sysmon event IDs
- Windows Event Log analysis for SOC

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented

---

