# SQ3: Doctors Orders

**Category:** OSINT + Privilege Escalation
**Date Completed:** 2026-12-16
**Room Link:** Not provided in chat; TryHackMe room name: SQ3: Doctors Orders

## Room Overview

A TryHackMe room where you investigate suspicious activity targeting a clinic, use OSINT to identify the attacker, trace their footprint, and then reproduce the break-in to gain user and root access.

## Key Concepts Learned

- OSINT investigation against an organization and its exposed services
- Identifying users and attacker footprints across "Cypher Creek" cyberspace
- DICOM and PACS/Orthanc exposure in healthcare environments
- AE Title identification and DICOM service enumeration
- DICOM command injection / unauthorized DICOM request abuse
- Retracing an attacker's path into a clinic system
- Linux privilege escalation via cron jobs and `tar` wildcard abuse
- Capturing user and root flags after exploitation

## Practical Answers / Notes

- **AE Title:** `HAYWRD_XR1` was identified as the likely Local / Calling AE Title.
- A second DICOM AE Title was also referenced: `CCPACS7QK2XM4RT9` as the Called / target AE Title.
- **user.txt flag:** No fixed public flag was available in the chat. It must be retrieved from the target instance after exploitation, typically from:
  - `/home/orthanc/user.txt`
  - or `/var/lib/orthanc/user.txt`
- **root.txt flag:** No fixed public flag was available in the chat. It must be retrieved after privilege escalation, typically from:
  - `/root/root.txt`
- Typical exploitation path discussed:
  - Enumerate DICOM services
  - Abuse DICOM command injection to gain access as the `orthanc` user
  - Escalate privileges using cron + `tar` wildcard abuse
  - Read `user.txt` and `root.txt`

## Tools Used

- OSINT search techniques
- DICOM enumeration / DICOM client tooling
- Nmap
- Linux shell
- Cron and `tar` for privilege escalation analysis

## SOC Analyst Perspective (Key Takeaways)

- Healthcare systems such as DICOM/PACS services are high-value targets and often exposed with weak configuration.
- AE Titles and DICOM service permissions should be treated as part of the attack surface and monitored for unusual associations.
- Command injection in medical imaging services can lead to direct host compromise, so SOC analysts should alert on anomalous DICOM requests and unexpected service interactions.
- Privilege escalation via cron jobs and `tar` wildcard abuse reinforces the need for least privilege, safe backup scripts, and monitoring of scheduled task changes.
- OSINT is not just reconnaissance for attackers; defenders can use it to understand exposed identities, services, and organizational leakage.
