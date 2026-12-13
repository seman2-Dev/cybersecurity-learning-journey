# Daily Learning Log — Day 04

**Date:** 2026-12-04 (Approx)
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 04

## Today's Activities

- **Room:** /home Alone (AoC Day 4)
- **Tasks Completed:** Investigated an abandoned Linux server using CLI commands.
- **Learning Category:** Linux Fundamentals / CLI

## What I Learned

1. **Basic Navigation:** Used `pwd`, `ls`, and `cd` to explore the filesystem.
2. **System Identification:** Used `whoami` and `hostname` to understand the environment.
3. **System Health:** Checked uptime (`uptime -p`), RAM (`free -h`), and disk space (`df -h`).
4. **Service Management:** Used `systemctl status` to check running services like Apache.
5. **File Reading & Piping:** Learned how to use `cat` and pipe (`|`) it into `less` to scroll through large files safely.

## Tools & Technologies

- Linux Terminal (Ubuntu)
- SSH
- Bash Scripting (reading)

## Practical Experience

I logged into `ECTO1-WEB` and discovered it had been running for over a year. By reading `notes.txt`, I learned the history of a forgotten project. Investigating further into `/var/www/ecto1/`, I found a script (`call-ecto1.sh`) that revealed the project was just a keyword-matching fake AI, and found the flag hidden in the script.

## Challenges Faced

- Remembering to use the `q` key to exit the `less` view.

## Key Takeaways

- The Linux terminal is powerful. You can learn a lot about a system just by using `cat`, `ls`, and `systemctl`.
- Scripts in web directories are a major security risk (Information Disclosure).

## 📂 Related Documentation

- 🔗 [Full Room Documentation: /home Alone (Day 04)](../../02-tryhackme-rooms/AoC-Day04-Home-Alone.md)

## Progress

- [x] Room Completed
- [x] Flag Captured: `THM{m3rry_chr1stm4s_mcsk1dy}`
- [x] Notes Updated
