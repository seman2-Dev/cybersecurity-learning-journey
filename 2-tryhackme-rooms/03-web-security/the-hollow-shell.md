# The Hollow Shell

**Category:** Web Security
**Date Completed:** 2026-12-23
**Room Link:** [FILL FROM LAB]

## Room Overview

Hacker Holidays 2026 (Day 10) web challenge where a Shoreline Display portal fails to validate uploaded shell archives, allowing Zip Slip and code execution.

## Key Concepts Learned

- Information disclosure via HTML comments
- Zip Slip (path traversal in ZIP archive entries)
- Manifest-based theme/shell upload exploitation
- Reverse shell via worker execution

## Practical Answers / Notes

- Flag: `THM{z1p_sl1pp3d_1nt0_a_sh3ll}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Inspect `/login` HTML comments | Found credentials `concierge:StayNoticed2024!` |
| 2 | Upload ZIP with `shell.json` and entry using `../` path traversal | Wrote Python file into `hooks/` directory (Zip Slip) |
| 3 | Start Netcat listener and trigger worker | Obtained reverse shell as `roomservice` |
| 4 | `cat /home/roomservice/flag.txt` | Retrieved the flag |

## Tools Used

- Web browser
- ZIP manipulation
- Netcat
- Python reverse shell

## SOC Analyst Perspective (Key Takeaways)

Highlights why archive extraction must validate entry paths; SOC analysts should monitor file uploads, suspicious ZIP structures, and unexpected child processes spawned by web workers.

