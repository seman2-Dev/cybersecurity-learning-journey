# Daily Learning Log — Day 10

**Date:** 2026-12-10 (Approx)
**Platform:** TryHackMe (Advent of Cyber 2026)
**Day:** Day 10

## Today's Activities

- **Room:** Let Myself In (AoC Day 10)
- **Tasks Completed:** Performed a SQL Injection to bypass an admin login.
- **Learning Category:** Web Security / SQL Injection

## What I Learned

1. **Authentication Bypass:** How to log into a system without knowing the password by manipulating the backend database query.
2. **SQLi Mechanics:** The breakdown of the famous `' OR 1=1 --` payload.
   - `'` to break out of the string.
   - `OR 1=1` to make the condition always true.
   - `--` to comment out the rest of the query (like the password check).
3. **The Fix:** Learned that **Parameterized Queries (Prepared Statements)** are the gold standard for preventing SQLi, as they treat input as data, not executable code.

## Tools & Technologies

- Web Browser (Login Portal)
- SQL (Basic Query Analysis)
- TryHackMe AttackBox

## Practical Experience

I accessed the Bank of Wareville's login portal. It had a live "Query Preview" which was a huge help. I watched how my input changed the SQL query. I typed `' OR 1=1 --` into the username field, which bypassed the password requirement entirely. I successfully logged in as the admin, captured the flag, and read the GET Bandits' operation files.

## Challenges Faced

- Understanding how the SQL comment (`--`) effectively removes the password check from the query.

## Key Takeaways

- **SQL Injection is still one of the most common web vulnerabilities.** It has been around for decades but still appears in modern breaches.
- As a defender, I must ensure proper input validation and parameterization are implemented in web apps.

## 📂 Related Documentation

- 🔗 [Full Room Documentation: Let Myself In (Day 10)](../../02-tryhackme-rooms/AoC-Day10-Let-Myself-In.md)

## Progress

- [x] Room Completed
- [x] Flag Captured: `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`
- [x] Notes Updated
