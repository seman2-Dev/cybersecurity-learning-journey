# Threat Hunting Simulator: Health Hazard

**Category:** SOC / Threat Hunting / SIEM (Splunk)
**Date Completed:** 2026-12-10
**Room Link:** <https://tryhackme.com/room/threathuntingsimulatorhealthhazard>

## Room Overview

This room simulates a threat hunting investigation inside Splunk, teaching how endpoint telemetry (Sysmon) is structured and how to hunt for malicious PowerShell execution and registry persistence.

## Key Concepts Learned

- **Sysmon EventCodes:**
  - EventCode `1`: A process started (Process Creation)
  - EventCode `13`: A registry value was set (Registry Value Set)
  - EventCode `22`: A DNS lookup (DNS Query)
- **Core Splunk Fields:**
  - `host`: The machine that generated the event
  - `source`: The log file or path
  - `sourcetype`: The format/type of log data
- **Threat Hunting Workflow:** Hunting for hidden PowerShell activity, persistence via Windows Run Keys, and submitting findings.

## Practical Answers / Notes

- Sysmon EventCode mapping:
  - `1` -> A process started
  - `13` -> A registry value was set
  - `22` -> A DNS lookup
- Splunk field telling which machine an event came from: `host`
- Hunt Tasks covered:
  - Task 3: How a Hunt Works
  - Task 4: The Tutorial Package
  - Task 5: The Hidden PowerShell
  - Task 6: The Run Key
  - Task 7: Submitting the Hunt
  - Task 8: Your Results

## Tools Used

- Splunk (SIEM)
- Sysmon Logs
- TryHackMe Threat Hunting Simulator

## SOC Analyst Perspective (Key Takeaways)

Proactive threat hunting goes beyond alert triage. Knowing Sysmon EventCodes (1, 13, 22) and Splunk's `host` field allows analysts to hunt for stealthy PowerShell execution, C2 DNS lookups, and Run Key persistence even when no automated alert has fired.
