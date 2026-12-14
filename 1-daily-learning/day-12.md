# Daily Learning Log — Day 12

**Date:** 2026-12-12 (Approx)
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 12

## Today's Activities

- **Room:** Last Cookie Standing (AoC Day 12)
- **Tasks Completed:** Exploited a Race Condition vulnerability using a Python concurrency script.
- **Learning Category:** Web Security / Race Condition

## What I Learned

1. **Race Conditions:** How simultaneous requests can bypass backend logic because of a "Time-of-Check to Time-of-Use" (TOCTOU) flaw.
2. **Concurrent Requests:** How to write a Python script (`ThreadPoolExecutor`) to send multiple POST requests at the exact same time.
3. **Backend Logic:** The importance of database locking and atomic operations to prevent duplicate actions.
4. **AI vs Backend:** Understood that the AI's recommendation wasn't the vulnerability; the vulnerability was the backend failing to enforce the rule.

## Tools & Technologies

- Python (`requests`, `concurrent.futures`)
- TryHackMe AttackBox
- Web Browser (Developer Tools / Network Tab)

## Practical Experience

I targeted the Wareville Incident Review Portal. After confirming that sequential clicks correctly blocked duplicate tokens, I used a Python script to fire 10 POST requests simultaneously to the `/issue-token` endpoint. Because the server couldn't update its state fast enough, it generated multiple tokens for a single report, giving me the flag `THM{one_token_too_many}`.

## Challenges Faced

- Understanding how the backend executes code line-by-line and where the delay (race window) occurs.

## Key Takeaways

- **Web applications are not always sequential.** We must test them under concurrent loads.
- As a developer, I must use database transactions and row locking for sensitive actions.
- As a SOC analyst, I should look for bursts of identical requests in logs (e.g., 10 requests in 10 milliseconds) as a sign of automated exploitation.

## 📂 Related Documentation

- 🔗 [Full Room Documentation: Last Cookie Standing (Day 12)](../../02-tryhackme-rooms/AoC-Day12-Last-Cookie-Standing.md)

## Progress

- [x] Room Completed
- [x] Flag Captured: `THM{one_token_too_many}`
- [x] Notes Updated
