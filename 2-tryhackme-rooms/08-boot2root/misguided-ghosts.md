# Misguided Ghosts

**Category:** Boot2Root / Container
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

A Docker/container escape and privilege escalation challenge involving SSH brute force and `tmux` session hijacking.

## Key Concepts Learned

- Docker container escape
- SSH credential brute force
- `tmux` session hijacking
- Host privilege escalation

## Practical Answers / Notes

- User flag: `{d0ck3r_35c4p3}`
- Root flag: `{p1v0t1ng_15_fun}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Escape Docker container | Reached host/network pivot |
| 2 | Brute-force SSH for user `hayley` | Obtained user access; read user flag |
| 3 | Hijack `tmux` session running as `root` | Root access; read root flag |

## Tools Used

- Docker
- SSH
- tmux

## SOC Analyst Perspective (Key Takeaways)

Highlights container escape and session hijacking risks; SOC should monitor container breakout indicators and privileged `tmux` sessions.
