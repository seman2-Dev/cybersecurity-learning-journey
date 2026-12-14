# 📅 Advent of Cyber 2026 - Day 12: Last Cookie Standing

## 🎯 Room Overview

**Goal:** Understand and exploit a **Race Condition** vulnerability in a web application. Learn how concurrent requests can bypass backend logic (TOCTOU - Time-of-Check to Time-of-Use) to generate duplicate tokens, and discover how to mitigate it.

**Category:** Web Security / Race Condition / Backend Logic
**Difficulty:** Medium
**Time Spent:** 60 mins

---

## 🧠 Core Concepts Learned

### 1. What is a Race Condition? (The Cookie Analogy)

- Imagine two elves trying to claim the *same* last cookie at the exact same time.
- Both check if the cookie is available, both see "yes" (because neither has taken it yet), and both claim it. Result: Two elves, one cookie.
- In web applications, this happens when multiple requests interact with the same resource before the app finishes updating its state.

### 2. The Backend Logic Flaw (TOCTOU)

The incident review portal followed this logic:

1. **Check:** Does the report already have an investigation token?
2. **Generate:** Create the token.
3. **Update:** Mark the report as processed.

- **The Flaw:** If 10 requests hit the server at the *exact same millisecond*, they all pass Step 1 (Check) because Step 3 (Update) hasn't happened yet. Result: 10 tokens are generated for one report.

### 3. Automating the Attack

- Manually clicking the button is too slow. You need concurrent requests.
- **Tool Used:** A simple Python script using `concurrent.futures.ThreadPoolExecutor` and the `requests` library to send 10 `POST` requests simultaneously to the endpoint: `/api/reports/12/issue-token`.

### 4. How to Fix a Race Condition (Mitigation)

- **Atomic Operations:** Handle validation and state changes as a single indivisible operation (like a database transaction).
- **Database Locking:** Lock the specific row in the database so other requests have to wait until the first one finishes.
- **Uniqueness Constraints:** Enforce a rule in the database (e.g., `UNIQUE(report_id)`) so it physically rejects a second token.
- **Idempotency:** Ensure repeated requests don't create new records.

---

## 🕵️ Investigation Walkthrough

### The Scenario

The GET Bandits are trying to exploit the Wareville Incident Review Portal. The portal issues investigation tokens based on reports. I needed to test if I could generate more than one token for a single report.

### Steps Taken

1. **Normal Testing:** Clicked "Issue Investigation Token" once. It worked. Clicked it again. The server correctly blocked it (sequential requests are safe).
2. **The Exploit:** I opened the AttackBox terminal and wrote a Python script using multithreading to send 10 requests at exactly the same time.
3. **The Result:** Because the requests were concurrent, the backend's "Check" step was bypassed 10 times before the "Update" step could execute. Multiple valid tokens were generated.
4. **The Flag:** By generating multiple tokens, the portal revealed the flag.

### Key Answers & Flag

- **Vulnerability:** Race Condition
- **Root Cause:** Timing
- **HTTP Method:** POST
- **Is the AI classifier the root cause?** Nay (No, it's a backend logic flaw).
- **Flag:** `THM{one_token_too_many}`

---

## 💡 Key Takeaways

- **AI is not the only target:** Even if you have an AI classifier, the underlying backend logic (like database updates) must be secure.
- **Concurrency is dangerous:** Web apps must be built to handle multiple requests hitting the same resource at the same time.
- **Defense is in the database:** The best way to stop this is at the database level (unique constraints, locking), not just in the application code.
