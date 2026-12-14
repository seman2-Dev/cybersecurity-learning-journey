# SOC Simulator — Introduction to Phishing

**Date Completed:** 2026-12-06
**Category:** SOC / Phishing
**Difficulty:** Easy

## Room Overview

Introduction to Security Operations Center (SOC) workflow with focus on phishing email investigation. Covers triage workflow, email header analysis, and escalation decisions.

## Learning Objectives

- Understand SOC Tier 1 analyst responsibilities
- Learn phishing email structure and indicators
- Practice email header analysis
- Perform alert triage and classification

## Key Concepts

1. **SOC Tiers**: Tier 1 (triage), Tier 2 (deep investigation), Tier 3 (threat hunting)
2. **Email headers**: From, Reply-To, Return-Path, SPF, DKIM, DMARC
3. **Phishing indicators**: spoofed sender, urgency, lookalike domains, malicious attachments
4. **Triage workflow**: Alert → Validate → Investigate → Classify → Escalate

## Tools Used

- MxToolbox
- CyberChef
- VirusTotal

## Practical Experience

Analyzed a phishing email end-to-end:

- Extracted sender IP and domain from headers
- Verified SPF/DKIM/DMARC status
- Identified From/Reply-To mismatch
- Traced shortened URL to final destination

## What I Learned

- **SPF/DKIM/DMARC** validation is the first line of defense.
- **Reply-To mismatch** is a strong phishing signal.
- Always verify sender through an out-of-band channel.

## Further Learning Resources

- Microsoft 365 Defender phishing playbook
- MITRE ATT&CK T1566 (Phishing)
