# Daily Learning Log — Day 07

**Date:** 2026-12-09
**Platform:** TryHackMe
**Day:** Day 07

## Today's Activities

- **Room:** SOC Simulator — Scenario 02
- **Tasks Completed:** Process-based investigation scenario
- **Learning Category:** SOC Simulation

## What I Learned

1. **Process tree analysis** — parent-child relationships
2. Suspicious process patterns:
   - `winword.exe` → `powershell.exe` (macro execution)
   - `cmd.exe` spawned by unusual parent
   - `lsass.exe` access attempts (credential dumping)
3. Living-off-the-land binaries (**LOLBins**)
4. Importance of **baseline behavior** for detection

## Tools & Technologies

- Process Explorer (intro)
- Sysmon-like logs (simulated)
- Event Viewer

## Practical Experience

**Scenario 02:** Multiple process creation alerts.

- Traced a chain: `outlook.exe` → `winword.exe` → `powershell.exe -enc ...`
- Decoded the base64 PowerShell command in CyberChef
- Found it attempted to download a payload
- Classified as **Malicious — Macro-based malware execution**

Full report: [`04-simulations/soc-simulator/scenario-02/investigation-report.md`]

## Challenges Faced

- Understanding obfuscated PowerShell commands.

## How I Solved Them

Used CyberChef "From Base64" and "UTF-16 Decode" operations.

## Key Takeaways

- Parent-child process anomalies = strong detection signal.
- Encoded PowerShell = red flag, always decode.

## Further Learning

- Sysmon full event IDs
- MITRE ATT&CK T1059 (Command & Scripting)

## Progress

- [x] Room Completed
- [x] Notes Updated
- [x] Practical Work Documented

---
