# Infinity Pool

**Category:** Boot2Root
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A Boot2Root hotel-themed challenge involving web command injection, internal services, and credential chaining.

## Key Concepts Learned

- OS command injection
- Internal service enumeration
- FreePBX/UCP credential leakage
- Voicemail and API key recovery
- Shell injection in export jobs

## Practical Answers / Notes

- User flag: `THM{n0_v1s1bl3_3dg3}`
- Root flag: `THM{tr4c3d_t0_th3_h0r1z0n}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `/internal/netcheck` command injection `1;cat /home/web/user.txt` | Read user flag |
| 2 | Watchtower console | Found FreePBX/UCP credentials |
| 3 | Voicemail review | Recovered automation API key |
| 4 | `POST /jobs/export` shell injection | Read root flag |

## Tools Used

- Browser
- Internal service enumeration

## SOC Analyst Perspective (Key Takeaways)

Highlights chained web-to-internal-service exploitation; SOC should monitor command injection attempts and anomalous internal API calls.
