# Cache Me Outside

**Category:** OSINT
**Date Completed:** 2026-12-27
**Room Link:** [FILL FROM LAB]

## Room Overview

An OSINT investigation tracking a retired hacker from a leaked conversation screenshot through public profiles, Git commit metadata, email auto-reply, and geolocation clues to determine his location and tram stop.

## Key Concepts Learned

- Image/screenshot OSINT pivoting
- Username enumeration across platforms (Komoot, GitHub, Threads)
- Git commit metadata & `.patch` email leakage
- Email auto-reply information disclosure
- Geolocation via billboard/business search and transit mapping

## Practical Answers / Notes

- Full name: `Jim Lee`
- Exposed email: `jimleepro1@gmail.com`
- Phone number: `+40 743 321 239`
- City: `Timișoara`
- Tram station (7 May 2026): `Piața Gheorghe Domășneanu`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Analyze leaked conversation screenshot | Found Komoot profile URL `komoot.com/user/5667624959835` |
| 2 | View Komoot profile | Identified name `Jim Lee` and `github.com/jiml33t` |
| 3 | Inspect `jiml33t/jiml33t` GitHub commit metadata / `.patch` | Found email `jimleepro1@gmail.com` |
| 4 | Send email to trigger auto-reply | Received phone number `+40 743 321 239` |
| 5 | Inspect Threads/Instagram profile `jiml33t` | Found billboard `IRIGAȚII.RO`, mapped to `Calea Buziașului 13, Timișoara` |
| 6 | Search nearby tram stops on Google Maps | Identified station `Piața Gheorghe Domășneanu` |

## Tools Used

- Web browser / OSINT search
- Komoot, GitHub, Threads/Instagram
- Email client (auto-reply test)
- Google Maps

## SOC Analyst Perspective (Key Takeaways)

Demonstrates how small digital footprints (commit metadata, auto-replies, transit photos) chain into full identity resolution. SOC/OSINT analysts can use this workflow for threat actor attribution and exposure assessments.
