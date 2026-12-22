# Capture Returns

**Category:** Web Security
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Bypass an improved CAPTCHA-protected login form using OCR automation and credential brute force.

## Key Concepts Learned

- CAPTCHA OCR bypass
- Automated login brute force
- Rate-limit/account-lockout handling
- Credential discovery

## Practical Answers / Notes

- `flag.txt`: `THM{7af71c3b1658eb524cc856d9c9aaf852}`
- Successful credentials observed in chat: `elias:bentley`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Use OCR (`pytesseract` + `Pillow`) on CAPTCHA | Solved CAPTCHA per login attempt |
| 2 | Automate login attempts with CAPTCHA submission | Avoided lockout and found `elias:bentley` |
| 3 | Log in and read `flag.txt` | Recovered flag |

## Tools Used

- Python
- pytesseract
- Pillow
- HTTP client

## SOC Analyst Perspective (Key Takeaways)

Shows why CAPTCHA alone is not brute-force protection; SOC should monitor automated login patterns and CAPTCHA-solving behavior.
