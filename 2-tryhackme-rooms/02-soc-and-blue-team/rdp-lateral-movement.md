# RDP Lateral Movement

**Category:** SOC / Blue Team / Threat Detection

## Room Overview

Investigated how attackers use Remote Desktop Protocol (RDP) to move laterally across a network after gaining initial access.

## Key Learnings

1. **What is Lateral Movement:** Techniques attackers use to move deeper into a network to find sensitive data.
2. **RDP Artifacts:** How to detect RDP usage via Windows Event Logs (Event ID 4624 - Logon Type 10).
3. **Suspicious Activity:** Look for RDP connections from unusual IPs, at odd hours, or using compromised standard user accounts.

## MITRE ATT&CK Mapping

- **T1021.001:** Remote Services: Remote Desktop Protocol
