# TakeOver

**Category:** OSINT / Web Security
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A subdomain enumeration challenge involving TLS certificate inspection and hidden subdomain discovery.

## Key Concepts Learned

- Subdomain enumeration over HTTPS
- TLS certificate SAN inspection
- Filtering baseline responses with `ffuf`
- Hidden subdomain discovery

## Practical Answers / Notes

- Flag: `flag{beea0d6edfcee06a59b83fb50ae81b2f}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Add `futurevera.thm` to `/etc/hosts` | Resolved target |
| 2 | `ffuf` DNS subdomain enumeration with `-fs 0,4605` | Found `support.futurevera.thm`, `blog.futurevera.thm` |
| 3 | Inspect TLS certificate SAN | Found hidden subdomain/flag |
| 4 | Add hidden subdomain to `/etc/hosts` | Accessed flag |

## Tools Used

- ffuf
- Browser
- OpenSSL/TLS certificate inspection

## SOC Analyst Perspective (Key Takeaways)

Shows how certificate transparency and SAN fields can leak hidden infrastructure; useful for asset discovery and attack surface monitoring.
