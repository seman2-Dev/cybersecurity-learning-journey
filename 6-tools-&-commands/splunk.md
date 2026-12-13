# Splunk — Cheat Sheet

## Purpose

SIEM / log analytics platform.

## Basic Search

```spl
index=windows sourcetype=WinEventLog:Security EventCode=4624
```
- Search Windows logon events

## Statistics

index=windows EventCode=4625
| stats count by src_ip, user
| where count > 10

### Time-based
index=windows EventCode=4624 earliest=-1h

# Common SOC Queries

### Failed logons spike
index=windows EventCode=4625
| stats count by user, src_ip
| where count > 20

### New user accounts
index=windows EventCode=4720
| table _time, user, Creator_User

### Process creation by suspicious parent
index=sysmon EventCode=1
| search ParentImage="*winword.exe" Image="*cmd.exe"

### Tips

1. Save common queries as saved searches
2. Use lookups for asset/user context
3. Build dashboards for daily SOC monitoring

---