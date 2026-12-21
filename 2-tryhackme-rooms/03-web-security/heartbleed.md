# HeartBleed

**Category:** Web / Network Security
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

Exploit the OpenSSL Heartbleed vulnerability to leak server memory and recover a hidden flag.

## Key Concepts Learned

- CVE-2014-0160 Heartbleed
- TLS/SSL memory disclosure
- OpenSSL version fingerprinting
- Leaking HTTP POST data from server memory

## Practical Answers / Notes

- Flag: `THM{sSl-Is-BaD}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `nmap` scan | Found port 443 open |
| 2 | `nmap --script ssl-heartbleed` | Confirmed Heartbleed vulnerability |
| 3 | Metasploit `auxiliary/scanner/ssl/openssl_heartbleed` | Leaked memory and recovered flag |

## Tools Used

- Nmap
- Metasploit

## SOC Analyst Perspective (Key Takeaways)

Heartbleed demonstrates why patching TLS libraries is critical; SOC analysts should detect vulnerable OpenSSL versions and anomalous TLS heartbeat traffic.
