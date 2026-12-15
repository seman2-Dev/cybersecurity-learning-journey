# SOC Simulator (Alert Triage)

**Category:** SOC Operations / Blue Team
**Date Completed:** December 2026
**Room Link:** <https://tryhackme.com/soc-sim/alert-queue>

## Room Overview

A simulated Security Operations Center environment where you must triage incoming alerts, differentiate between true and false positives, and write incident reports.

## Key Concepts Learned

* **Alert Triage:** Investigating alerts for Phishing and Firewall blocks.
* **True vs. False Positives:** Determining if an alert is a legitimate attack or benign activity (e.g., HR onboarding emails).
* **Incident Reporting:** Documenting affected entities (senders, recipients, URLs), reasons for classification, and recommended remediation.

## Practical Answers / Notes

* **Alert 8814 (Phishing):** Classified as **False Positive**. The email was a legitimate HR onboarding message; domain matched the link, and no malicious intent was found.
* **Alert 8815, 8817, 8818 (Phishing):** Classified as **True Positive**. Malicious domains (`m1crosoftsupport.co`, `amazon.biz`) using typosquatting and urgency to steal credentials.
* **Alert 8816 (Firewall):** Classified as **True Positive**. Malicious URL (`bit.ly` link) blocked by the firewall.
* **Action:** Escalation was not required for these specific blocked/contained events, but reports were filed detailing the IoCs (Indicators of Compromise).

## Tools Used

* SOC Simulator Dashboard
* SIEM

## SOC Analyst Perspective (Key Takeaways)

This is the core day-to-day job of a Tier 1 SOC Analyst. Learning how to quickly analyze an alert, gather context (e.g., checking if a link was clicked), write a concise report, and accurately classify it as TP/FP prevents alert fatigue and ensures real threats are escalated.

