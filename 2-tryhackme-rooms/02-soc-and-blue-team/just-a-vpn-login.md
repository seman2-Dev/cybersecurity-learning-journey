# Just a VPN Login

**Category:** Threat Intelligence / SOC
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A threat intelligence investigation into a suspicious VPN login and malicious binary using TryDetectThis.

## Key Concepts Learned

- Threat intelligence enrichment
- ASN and IP reputation
- File hash analysis
- TLS certificate SAN pivoting
- YARA rule review
- MITRE ATT&CK mapping

## Practical Answers / Notes

- ASN: `212238`
- Service: `VPN`
- Filename: `zY9sqWs.exe`
- Microsoft signature: `Trojan:Win32/LummaStealer.PM!MTB`
- Domains linked via certificate: `151`
- YARA condition line: `uint16(0) == 0x5a4d and any of them`
- Report title: `Behind the Curtain: How Lumma Affiliates Operate`
- Collaborating team: `GhostSocks`
- Android-targeting infostealer: `CraxsRAT`
- MITRE ATT&CK sub-technique: `T1583.003`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | TryDetectThis search IP `37.19.201.132` | ASN `212238`, service `VPN` |
| 2 | Search hash `b8e02...5630` | Filename and Microsoft signature |
| 3 | Inspect HTTPS certificate SAN | `151` linked domains |
| 4 | Review YARA rule | Condition line |
| 5 | Read threat intel report | Title, GhostSocks, CraxsRAT, T1583.003 |

## Tools Used

- TryDetectThis

## SOC Analyst Perspective (Key Takeaways)

Demonstrates TI pivoting from IP to hash to infrastructure; SOC analysts use this workflow for alert triage and incident response.
