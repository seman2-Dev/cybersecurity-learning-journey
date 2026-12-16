# Moniker Link (CVE-2024-21413)

**Category:** Vulnerability Analysis / Exploitation
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/monikerlink>

## Room Overview

This room focuses on CVE-2024-21413, a critical Microsoft Outlook vulnerability that bypasses Protected View, allowing attackers to execute code or leak NetNTLM hashes.

## Key Concepts Learned

* **CVE Analysis:** Understanding the mechanics of the Moniker Link vulnerability.
* **Credential Harvesting:** Using a malicious link to force an SMB connection and capture a NetNTLMv2 hash.
* **Detection Engineering:** Creating YARA rules and identifying network traffic via Wireshark.

## Practical Answers / Notes

* **Tool used to capture the hash:** `Responder`
* **Hash type captured:** `netNTLMv2`
* **Detection Tool:** `YARA` / `Wireshark`
* **Flag:** `THM{M0n1k3r_L1nk_3xpl01t3d}`

## Tools Used

* Responder
* YARA
* Wireshark

## SOC Analyst Perspective (Key Takeaways)

This room is incredibly relevant for SOC. When new CVEs drop (especially in ubiquitous software like Outlook), analysts must quickly understand the exploitation vector. Recognizing internal SMB traffic to external IPs, or spotting NetNTLM authentication attempts to unknown hosts, are critical detection rules for this type of exploit.
