# Towel on the Sunbed

**Category:** Web Exploitation / Business Logic
**Date Completed:** 2026-12-27
**Room Link:** [FILL FROM LAB]

## Room Overview

Hacker Holidays 2026 (Day 8) web challenge involving a daily crypto rewards app ("Ponzi") where a race condition in the 24-hour reward claim allows multiple claims and unlocks the Whale Vault.

## Key Concepts Learned

- Business logic vulnerability
- Race condition in time-gated reward claims
- Concurrent HTTP request abuse (Burp Suite / Turbo Intruder)
- Time-of-check to time-of-use (TOCTOU) gap

## Practical Answers / Notes

- Required balance for Whale Vault: 150 PONZI (3 claims of 50 PONZI instead of 1 per 24 hours)
- Flag: `THM{t0w3l_0n_th3_sunb3d_d0ubl3_sp3nt}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Register guest account on `http://MACHINE_IP:3000` | Explored Ponzi reward mechanism |
| 2 | Inspect daily claim request in Burp Suite | Identified 24-hour timer validation |
| 3 | Send concurrent/simultaneous claim requests (race condition) | Claimed reward multiple times before timer updated |
| 4 | Reach 150 PONZI balance and access Whale Vault | Retrieved flag `THM{t0w3l_0n_th3_sunb3d_d0ubl3_sp3nt}` |

## Tools Used

- Web browser
- Burp Suite (or concurrent HTTP request tool)

## SOC Analyst Perspective (Key Takeaways)

Race conditions bypass intended business limits without exploiting memory corruption. SOC analysts should monitor bursty duplicate API requests from a single session/user and flag anomalous state transitions.
