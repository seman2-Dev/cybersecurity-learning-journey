# Daily Learning Log — Day 16

**Date:** 2026-12-16
**Platform:** TryHackMe
**Day:** Day 16
**Current Streak:** 16 Days 🔥

## Today's Activities

- **Room:** AoC 2026 — Day 16: Footprints in the Snow
- **Category:** Linux Log Analysis / SSH Brute-Force / Incident Detection
- **Status:** Completed (after revisiting Task 4)

## What I Learned

1. How SSH password vs key authentication works.
2. How attackers use Hydra for SSH brute-force attacks.
3. How to analyze `/var/log/auth.log.1` using `grep` to spot:
   - `Failed password`
   - `invalid user`
   - `Accepted password`
4. How to identify attacker IP, targeted users, existing account, and crack timestamp.

## Practical Answers

- UID on compromised host: `1002`
- Brute-force tool: `hydra`
- Server under brute-force: `Yea`
- Attacker IP / Targeted users / Existing user / Crack time: **[from lab log]**

## Tools Used
- SSH, Linux CLI (`grep`, `awk`, `sort`, `uniq`)

## Key Takeaways
- Repeated failed logins + one Accepted password = classic brute-force compromise.
- Defend SSH with keys, fail2ban, and monitoring of `auth.log`.
