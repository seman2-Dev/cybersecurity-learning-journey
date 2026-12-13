# Daily Learning Log — Day 08

**Date:** 2026-12-10
**Platform:** TryHackMe
**Day:** Day 08

## Today's Activities

- **Room:** Suspicious Parent-Child Process Analysis
- **Tasks Completed:** Deep-dive into process investigation
- **Learning Category:** Threat Detection / Process Investigation

## What I Learned

1. **Process lineage** — why parent matters
2. Legitimate vs suspicious chains:
   - ✅ `explorer.exe` → `chrome.exe`
   - ❌ `winword.exe` → `cmd.exe` → `powershell.exe`
3. **MITRE ATT&CK techniques**:
   - T1059.001 — PowerShell
   - T1204 — User Execution
   - T1566 — Phishing
4. Using **Sigma rules** concept for detection

## Tools & Technologies

- Process Hacker
- Sysmon logs
- MITRE ATT&CK Navigator

## Practical Experience

Investigated a sample alert:

- Process chain: `excel.exe` → `cmd.exe` → `certutil.exe -urlcache -f http://...`
- `certutil` is a **LOLBin** used to download malware
- Correlated with Event ID 4688 (process creation)
- Classified as **Suspicious — Possible malware download**
- Mapped to MITRE T1105 (Ingress Tool Transfer)

Full report: [`03-soc-investigations/process-investigation/case-002.md`]

## Challenges Faced

- Remembering which parent-child chains are legitimate.

## How I Solved Them

Created a "Suspicious Process Chain Cheatsheet" for future reference.

## Key Takeaways

- `certutil.exe` downloading = almost always malicious in enterprise.
- Context + baseline = good detection.

## Further Learning

- Sigma rule writing
- Sysmon configuration best practices

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented

---
