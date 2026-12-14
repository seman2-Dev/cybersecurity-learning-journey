# Daily Learning Log — Day 08

**Date:** 2026-12-08 (Approx)
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 08

## Today's Activities

- **Room:** Behind Every Door (AoC Day 8)
- **Tasks Completed:** Explored hidden directories and learned how to use Gobuster.
- **Learning Category:** Web Enumeration / Directory Brute-forcing

## What I Learned

1. **The "Supply Closet" Analogy:** Just because a web page isn't linked on the menu doesn't mean it doesn't exist. Hidden directories are a goldmine for attackers.
2. **Dictionary vs. Pure Brute-Force:**
   - Dictionary attack uses a wordlist of common names (fast).
   - Pure brute-force tries every combination (slow). Gobuster defaults to dictionary attacks.
3. **Gobuster Basics:** How to use `gobuster dir -u <URL> -w <wordlist>` to scan for hidden files and directories.
4. **HTTP Status Codes in Enumeration:** Understanding that `200 OK` means the directory exists, while `404 Not Found` means it doesn't.

## Tools & Technologies

- Gobuster (Directory brute-forcing tool)
- TryHackMe AttackBox
- Web Wordlists (Dirbuster lists)

## Practical Experience

I investigated how the GET Bandits took control of a website by finding an unlinked admin panel or backup directory. By simulating a directory brute-forcing attack, I learned how automated tools can find "doors with no signs" in a matter of seconds, which would be impossible to find by guessing manually.

## Challenges Faced

- Understanding how wordlists work and why the order of words matters for speed.

## Key Takeaways

- Web servers often have leftover development files, backup folders, or admin panels exposed.
- As a defender, I should ensure proper `robots.txt` (though not a real defense) and server configurations are set to block unauthorized access to sensitive paths.

## 📂 Related Documentation

- 🔗 [Full Room Documentation: Behind Every Door (Day 08)](../../02-tryhackme-rooms/AoC-Day08-Behind-Every-Door.md)

## Progress

- [x] Room Completed
- [x] Notes Updated
