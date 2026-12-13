# SOC Investigation Report — Alert Triage Batch

## Case Information

- **Case ID:** CASE-003
- **Date:** 2026-12-12
- **Alert Name:** Batch Triage — 10 Alerts
- **Severity:** Mixed
- **Category:** Alert Triage
- **Platform:** TryHackMe

## 1. Alert Overview

Triaged 10 incoming SIEM alerts across different categories.

## 2. Affected Entities

| Alert | Host | User | Type |
| ------- | ------ | ------ | ------ |
| A-01 | ws-01 | admin | Scheduled scan (FP) |
| A-02 | ws-02 | j.smith | Failed logon spike (TP) |
| A-03 | ws-03 | m.jones | Malware hash match (TP) |
| A-04 | ws-04 | system | Patch install (FP) |
| A-05 | srv-01 | sa | Admin login (FP) |
| A-06 | ws-05 | unknown | Suspicious login (TP) |
| A-07 | ws-06 | user | Antivirus update (FP) |
| A-08 | ws-07 | user2 | Phishing click (TP) |
| A-09 | ws-08 | admin | Legit remote access (FP) |
| A-10 | srv-02 | svc_acct | Lateral movement (Escalate) |

## 3. Investigation

Applied **5-question triage framework** to each alert:

1. Is it expected?
2. Does it match known patterns?
3. Is the source trusted?
4. What's the impact if real?
5. Can I verify quickly?

## 4. Findings

- **6 False Positives** — expected activity
- **3 True Positives** — required response
- **1 Escalated** — possible APT

## 5. Analysis

Batch triage requires efficiency. Key skills:

- Fast validation using historical context
- Clear documentation
- Timely escalation for critical items

## 6. Final Classification

- **Classifications:** 6 FP, 3 TP, 1 Escalated
- **Reason:** Standard triage process applied to each

## 7. Lessons Learned

- Context (asset criticality, user role) speeds up triage
- Escalating early is better than missing an APT

## 8. References

- TryHackMe: Alert Triage Fundamentals
- SOC triage playbook (generic)
