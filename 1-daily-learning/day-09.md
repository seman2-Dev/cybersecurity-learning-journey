# Daily Learning Log — Day 09

**Date:** 2026-12-09 (Approx)
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 09

## Today's Activities

- **Room:** Next Door Neighbour (AoC Day 9)
- **Tasks Completed:** Exploited an IDOR vulnerability on a web portal.
- **Learning Category:** Web Security / IDOR

## What I Learned

1. **IDOR (Insecure Direct Object Reference):** The concept of changing a number in the URL (like `user_id=54` to `user_id=1`) to access data that doesn't belong to me.
2. **The Coat Check Analogy:** A perfect way to explain IDOR. The site gives you the "coat" (data) without checking your "face" (identity), as long as you present a valid "ticket" (ID).
3. **AuthN vs. AuthZ:** Understanding that the website failed because it only checked if I was logged in, but didn't check if I was authorized to see *that specific* account.
4. **Enumeration:** How attackers automate IDOR to dump entire databases by writing a simple script.

## Tools & Technologies

- Web Browser (URL Manipulation)
- TryHackMe AttackBox

## Practical Experience

I logged into the Gazette portal as McSkidy. I noticed the URL was `account.php?user_id=54`. I manually changed the `user_id` parameter to `1`, which gave me access to the Head of Security's private notes, revealing the flag. I realized the server had absolutely no authorization checks in place.

## Challenges Faced

- Realizing how extremely simple it is to exploit this vulnerability (no hacking tools needed, just typing in the address bar).

## Key Takeaways

- **Always implement server-side authorization.** Never trust the client's browser to restrict access.
- **Don't just hide the ID.** Hiding the parameter or using guessable IDs is not security; it's an illusion of security.

## 📂 Related Documentation

- 🔗 [Full Room Documentation: Next Door Neighbour (Day 09)](../../02-tryhackme-rooms/AoC-Day09-Next-Door-Neighbour.md)

## Progress

- [x] Room Completed
- [x] Flag Captured: `THM{n3v3r_ch3ck3d_th3_t1ck3t}`
- [x] Notes Updated
