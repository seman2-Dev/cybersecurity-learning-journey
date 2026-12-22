# Grand Larceny Auto II

**Category:** Reverse Engineering / Web API
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Sequel reversing challenge where the in-game vault flag is a decoy and the real flag requires forging a staff role through the game's backend API.

## Key Concepts Learned

- Client/backend API reverse engineering
- `/session` → `/checkpoint` chain
- Role forgery and SHA-1/HMAC logic
- Decoy vs real flag handling

## Practical Answers / Notes

- Room submission flag: `THM{Th4ts_th3_wr0ng_g4m3_t0mmy}`
- Note: briefing says vault flag is a decoy; real flag requires staff-role forgery via `/claim` [FILL FROM LAB if platform rejects decoy]

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Reverse `PoPClient.cs` | Found API communication logic |
| 2 | Follow `/session` → `/checkpoint` chain (5 steps) | Reached claim flow |
| 3 | Forge `staff` role using SHA-1 of stash order | Attempted real flag retrieval via `/claim` |

## Tools Used

- dnSpy / decompiler
- HTTP client/proxy

## SOC Analyst Perspective (Key Takeaways)

Highlights why client-side game logic is not trust boundary; SOC should monitor API role manipulation and forged claims.
