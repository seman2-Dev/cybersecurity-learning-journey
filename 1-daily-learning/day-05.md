# Daily Learning Log — Day 05

**Date:** 2026-12-05 (Approx)
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 05

## Today's Activities

- **Room:** Open House (AoC Day 5)
- **Tasks Completed:** Performed OSINT on a target website, found hidden directories, and extracted metadata from a PDF.
- **Learning Category:** OSINT / Reconnaissance

## What I Learned

1. **OSINT is powerful:** I learned how attackers use public info (like a company's staff page) to guess email address formats.
2. **Robots.txt leaks info:** I learned that `robots.txt` tells search engines what *not* to crawl, but it often reveals hidden directories to attackers.
3. **Metadata Extraction:** Using `exiftool` in Linux, I can extract hidden data from files (like usernames, GPS coordinates, and software versions).
4. **Username Tracking:** If a username is found once, it can be searched across the internet (using tools like Sherlock) to link identities together.

## Tools & Technologies

- TryHackMe AttackBox (Linux)
- Firefox Web Browser
- `exiftool` (Metadata extraction CLI tool)

## Practical Experience

I investigated the Wareville Gazette website. After finding their email format, I checked `robots.txt` and discovered a hidden directory. There, I downloaded an annual report PDF. Using `exiftool`, I extracted the author's username from the metadata. Finally, I searched that username on the site and linked it to a specific employee's real name and bio. This showed me exactly how phishing emails are personalized.

## Challenges Faced

- Realizing how much sensitive data is hidden in plain sight and how easily it can be weaponized.

## Key Takeaways

- Never publish files with uncleaned metadata.
- Do not trust `robots.txt` to hide sensitive information; use proper authentication.
- The best defense against OSINT-based phishing is limiting what you share publicly and avoiding username reuse.

## 📂 Related Documentation

- 🔗 [Full Room Documentation: Open House (Day 05)](../../02-tryhackme-rooms/AoC-Day05-Open-House.md)

## Progress

- [x] Room Completed
- [x] Notes Updated
