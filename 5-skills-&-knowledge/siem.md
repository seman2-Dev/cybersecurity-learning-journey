# SIEM Knowledge Base

## What is SIEM?

**Security Information and Event Management** — centralizes logs, correlates events, and generates alerts.

## Key Features

1. **Log collection** — from many sources
2. **Normalization** — standardize formats
3. **Correlation** — detect patterns
4. **Alerting** — notify analysts
5. **Dashboards** — visualize trends

## Popular SIEMs

- Splunk
- Microsoft Sentinel
- IBM QRadar
- Elastic Security

## SOC Workflow in SIEM

1. Alert arrives
2. Analyst reviews alert details
3. Pivots to related events via search
4. Classifies (TP/FP)
5. Documents and escalates/closes

## Common Queries (Splunk style)

```spl
index=windows EventCode=4625
| stats count by src_ip, user
| where count > 10
```

- Failed logons per source/user, filtered to >10 events

---