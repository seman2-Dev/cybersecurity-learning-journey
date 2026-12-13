# SOC Investigation Report — Phishing Analysis

## Case Information

- **Case ID:** CASE-001
- **Date:** 2026-12-07
- **Alert Name:** Suspicious Email — Possible Phishing
- **Severity:** High
- **Category:** Phishing
- **Platform:** TryHackMe

## 1. Alert Overview

User reported an email claiming to be from PayPal requesting urgent account verification. Email contained a login link.

## 2. Affected Entities

- **Host:** user-workstation-01
- **User:** <j.doe@company.com>
- **Process:** outlook.exe
- **Sender IP:** 185.x.x.x (obfuscated)
- **Domain:** paypa1-secure-verify[.]com

## 3. Investigation

1. Extracted email headers:
   - **From:** `security@paypa1-secure-verify[.]com`
   - **Reply-To:** `paypal-help@mail-relay[.]xyz`
   - **Return-Path:** different from From
2. Checked SPF/DKIM/DMARC → **All FAIL**
3. Extracted link from email body → redirected to `paypa1-secure-verify[.]com/login`
4. Checked domain age → 2 days old
5. Checked VirusTotal → 4/90 vendors flagged as phishing

## 4. Findings

- Lookalike domain (`paypa1` vs `paypal` — number 1 instead of l)
- SPF/DKIM/DMARC all failed
- Reply-To does not match From
- Newly registered domain
- VirusTotal multi-vendor flag

## 5. Analysis

This is a classic **credential phishing** attempt using:

- Lookalike domain (typosquatting)
- Failed email authentication
- Urgency pressure
- Fake login page

## 6. Final Classification

- **Classification:** True Positive — Phishing
- **Reason:** Multiple independent phishing indicators confirmed

## 7. Lessons Learned

- Always verify SPF/DKIM/DMARC
- Domain age is a fast phishing signal
- Reply-To mismatch is a strong indicator

## 8. References

- MITRE ATT&CK T1566.002 (Spearphishing Link)
- TryHackMe Room: Phishing Emails in Action
