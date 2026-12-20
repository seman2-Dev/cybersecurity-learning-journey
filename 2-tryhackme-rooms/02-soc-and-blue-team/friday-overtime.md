# Friday Overtime

**Category:** SOC / Cyber Threat Intelligence  
**Date Completed:** 2026-12-20  
**Room Link:** <https://tryhackme.com/room/fridayovertime>

## Room Overview

A Cyber Threat Intelligence Analyst scenario where you investigate malware samples submitted by SwiftSpend Finance through the DocIntel platform, extract hashes, identify the malware framework, map behaviour to MITRE ATT&CK, and defang/analyse IOCs.

## Key Concepts Learned

- Cyber Threat Intelligence ticket triage and malware sample handling
- Extracting and verifying file hashes from malware samples
- Identifying DLL add-on modules used by the MgBot malware framework
- Mapping malware behaviour to MITRE ATT&CK techniques
- Defanging malicious URLs and IP addresses with CyberChef
- Threat intelligence correlation using VirusTotal and IOC pivoting
- Identifying C&C infrastructure and Android spyware samples
- Documenting findings for mitigation and recovery reporting

## Practical Answers / Notes

- **Who shared the malware samples?** `Oliver Bennett`
- **SHA1 hash of `pRsm.dll` inside `samples.zip`:** `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8`
- **Malware framework utilizing these DLLs as add-on modules:** `MgBot`
- **MITRE ATT&CK Technique linked to using `pRsm.dll`:** `T1123` (Audio Capture)
- **CyberChef-defanged URL of the malicious download location first seen on 2020-11-02:** `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296[.]exe`
- **CyberChef-defanged IP address of the C&C server first detected on 2020-09-14:** `122[.]10[.]90[.]12`
- **MD5 hash of the SpyAgent family spyware hosted on the same IP targeting Android devices in Jun 2025:** `951F41930489A8BFE963FCED5D8DFD79`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Start the lab machine and connect via AttackBox | [FILL FROM LAB] |
| 2 | Log in to DocIntel using `ericatracy` / `Intel321!` | Access the SwiftSpend Finance ticket and malware sample details |
| 3 | Wait for the initial `502 Bad Gateway` page to clear, then refresh Chromium | DocIntel takes about 5 minutes to finish starting after VM boot |
| 4 | Extract `samples.zip` and locate `pRsm.dll` | [FILL FROM LAB] |
| 5 | `sha1sum pRsm.dll` | Obtained the SHA1 hash of `pRsm.dll` |
| 6 | Use CyberChef to defang the malicious download URL | Produced the defanged URL answer |
| 7 | Use CyberChef to defang the C&C IP address | Produced the defanged IP answer |
| 8 | Use VirusTotal “Relations” tab for `122.10.90.12` | Identified the SpyAgent Android sample MD5 |

## Tools Used

- DocIntel
- CyberChef
- VirusTotal
- `sha1sum`
- AttackBox
- Chromium / web browser
- Text editor

## SOC Analyst Perspective (Key Takeaways)

This room mirrors real CTI and SOC triage work: receiving suspicious samples, safely handling them, extracting hashes, identifying malware families, mapping behaviour to MITRE ATT&CK, defanging IOCs, and pivoting through threat intelligence platforms. These skills are directly applicable to malware triage, IOC enrichment, C&C identification, and producing actionable intelligence for incident response and mitigation.
