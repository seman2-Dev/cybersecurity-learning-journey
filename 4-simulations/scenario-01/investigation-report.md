# SOC Simulation — Scenario 01 Investigation Report

## Case Information

- **Case ID:** SIM-01-2026
- **Date:** 2026-12-08
- **Alert Name:** Phishing Alert Batch
- **Severity:** High
- **Category:** Phishing
- **Platform:** TryHackMe SOC Simulator

## 1. Alert Overview

5 phishing alerts triggered by email gateway. Investigated each email in parallel and prioritized by risk.

## 2. Affected Entities

- **Alerts:** 5 emails to different users
- **Users:** j.doe, m.smith, a.khan, s.roy, t.hasan
- **Domains:** analyzed 5 different sender domains

## 3. Investigation

### Email 1 (j.doe)

- Sender: `no-reply@paypa1-secure.com`
- SPF/DKIM/DMARC: FAIL
- Link: fake login page
- **Verdict:** TRUE POSITIVE

### Email 2 (m.smith)

- Sender: `noreply@microsoft-support.com`
- SPF pass, DKIM pass
- Content: security alert, no link
- **Verdict:** FALSE POSITIVE (legit)

### Email 3 (a.khan)

- Sender: `hr@company-payroll-verify.com`
- Domain registered 1 day ago
- Contains attachment `.docm`
- **Verdict:** TRUE POSITIVE (malicious attachment)

### Email 4 (s.roy)

- Sender: `news@techcrunch.com` — known domain
- Content: newsletter
- **Verdict:** FALSE POSITIVE

### Email 5 (t.hasan)

- Sender: `it-support@compnay.com` (typosquat — compnay vs company)
- Requested password reset via link
- **Verdict:** TRUE POSITIVE

## 4. Findings

- **2 True Positives**, 3 False Positives (re-analysis refined original count)
- Common attack vectors: lookalike domain, malicious attachment
- Two emails used urgency

## 5. Analysis

Phishing triage requires fast cross-checking:

- SPF/DKIM/DMARC fail = strong signal
- Domain age = quick check
- Typosquatting in domain name = red flag

## 6. Final Classification

- **Classification:** 2 True Positive, 3 False Positive
- **Reason:** Evidence-based per-email verdicts

## 7. Lessons Learned

- Batch investigation scales better with a checklist
- Domain age is a 30-second quick win
- Escalate with full evidence to build trust

## 8. References

- TryHackMe SOC Simulator
- MITRE T1566.002
