# Phishing Analysis Fundamentals

**Category:** SOC, Email Security, Phishing Analysis  
**Date Completed:** 2026-12-17  
**Room Link:** <https://tryhackme.com/room/phishingemails1tryoe>

---

## Room Overview

This room introduces the foundational skills required to inspect and analyze suspicious emails. It covers email components, protocols, header analysis, and techniques for identifying malicious links, attachments, and spoofed senders.

---

## 🛠️ Commands & Steps Used (Tier-1 Workflow)

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Save raw email as `email.eml` (do not click links) | Preserve evidence |
| 2 | `cat email.eml \| head -60` | View raw headers/body |
| 3 | `grep -i "^Received:" email.eml` | Trace hops bottom-up to origin IP |
| 4 | `grep -iE "^(From\|Return-Path\|Reply-To\|Message-ID\|Authentication-Results):" email.eml` | Compare sender alignment & SPF/DKIM/DMARC |
| 5 | Extract URLs & defang (`hxxp://domain[.]com`) | Safe IOC sharing |
| 6 | `base64 -d attachment.b64 > attachment.bin` | Decode Base64 attachment |
| 7 | `sha256sum attachment.bin` | Hash for VirusTotal lookup |
| 8 | VirusTotal / URLScan.io / MXToolbox | Reputation & header validation |
| 9 | CyberChef → "Defang URL" / "Extract URLs" | Clean IOCs |
| 10 | Verdict: Benign / Spam / Phishing / Credential Harvesting / Malware | Document + escalate/purge/block |

> Note: Exact task answers for this room were not captured in the chat; fill from lab if required.

---

## Key Concepts Learned

- Structure of an email: Envelope, Headers (`From`, `Return-Path`, `Received`, `Reply-To`), Body, Attachments
- Email protocols:
  - **SMTP** — sending/push (ports 25, 587, 465)
  - **POP3** — download/pull (ports 110, 995)
  - **IMAP** — sync/pull (ports 143, 993)
- Email authentication mechanisms: **SPF**, **DKIM**, **DMARC**
- Inspecting raw `.eml` files and tracing true origin via `Received` headers
- Identifying phishing indicators: display name spoofing, mismatched `Reply-To`, urgency/social engineering, suspicious URLs, malicious attachments
- Defanging malicious URLs and IOCs for safe sharing and threat intelligence

---

## Important Distinctions

### Envelope vs Header

- **Envelope:** SMTP `MAIL FROM` / `RCPT TO`; often reflected in `Return-Path`.
- **Header:** Visible `From:` address shown to the user.
- Mismatch between envelope sender and visible `From:` = common spoofing indicator.

### SPF, DKIM, and DMARC

- **SPF:** Checks sending IP against domain's DNS TXT record.
- **DKIM:** Verifies cryptographic signature in email headers.
- **DMARC:** Ties SPF/DKIM results to visible `From:` domain; policy options: `p=none`, `p=quarantine`, `p=reject`.
- *Note:* Alignment between authenticated domain and visible `From:` domain matters.

---

## Header Analysis Checklist

- Read `Received:` headers bottom-up (each hop = mail server).
- Identify first external hop and its IP.
- Compare `Return-Path`, `From`, `Reply-To`.
- Check `Message-ID` domain consistency.
- Review `X-*` headers (`X-Mailer`, `X-Originating-IP`).
- Look for timestamp/timezone anomalies.
- Inspect `Authentication-Results` for SPF/DKIM/DMARC.

---

## Attachment Analysis

Suspicious file types: `.html`, `.htm`, `.docx`/`.xlsx` with macros, `.iso`, `.img`, `.lnk`, `.js`, password-protected archives.
Additional checks: Base64-encoded attachments in raw `.eml`, hash extraction, VirusTotal / Hybrid Analysis lookup.

---

## URL Analysis

- Defang before sharing: `hxxp://example[.]com`
- Check for redirects, shorteners, Punycode/IDN homoglyphs, lookalike domains.
- Tools: URLScan.io, VirusTotal, CyberChef, Any.run

---

## SOC Tier 1 Triage Workflow

1. Preserve raw `.eml`. Do not click links/open attachments.
2. Extract and analyze headers (hops, auth results, sender alignment).
3. Extract URLs and attachments (defang URLs, hash attachments, sandbox detonate if needed).
4. Determine verdict: Benign / Spam / Phishing / Credential Harvesting / Malware.
5. If malicious: purge mailboxes, block sender/IP/domain/URL, escalate, document IOCs.

---

## IOC Template

```text
Sender IP:
Envelope From:
Header From:
Reply-To:
Return-Path:
Subject:
Message-ID:
URLs (defanged):
Attachment names + SHA256:
SPF/DKIM/DMARC:
Verdict:
