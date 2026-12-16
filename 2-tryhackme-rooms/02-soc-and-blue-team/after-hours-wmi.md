# After Hours (Windows Forensics)

**Category:** Digital Forensics / Windows Internals
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/room/hh-afterhours>

## Room Overview

A deep-dive forensics challenge requiring the analysis of Windows Management Instrumentation (WMI) to find hidden, fileless malware persistence.

## Key Concepts Learned

* **WMI Persistence:** How attackers use WMI to execute code without dropping traditional executables on disk.
* **OBJECTS.DATA Analysis:** Digging into raw WMI repository files to find hidden custom classes.
* **Payload Decoding:** Extracting and reversing obfuscated scripts found within WMI properties.

## Practical Answers / Notes

* **Flag:** `THM{P4tch_op3ned_th3_BacKd00r}`
* **Methodology:** Tools like Autoruns missed the persistence. By manually parsing the `OBJECTS.DATA` file, a malicious class named `Win32_HardwareTelemetry` was found. The embedded payload was extracted and decoded to reveal the flag.

## Tools Used

* WMI Explorer / WMI Parser (Python)
* CyberChef

## SOC Analyst Perspective (Key Takeaways)

Attackers use "Living off the Land" (LotL) and fileless malware to evade traditional Antivirus. Understanding WMI forensics is critical for threat hunters. You must know how to query WMI repositories (`Get-WmiObject`) to find malicious event consumers that trigger malicious payloads.
