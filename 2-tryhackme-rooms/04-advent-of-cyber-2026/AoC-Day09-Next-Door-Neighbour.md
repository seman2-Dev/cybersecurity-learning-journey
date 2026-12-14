# 📅 Advent of Cyber 2026 - Day 9: Next Door Neighbour

## 🎯 Room Overview

**Goal:** Understand and exploit an **IDOR (Insecure Direct Object Reference)** vulnerability. Learn the difference between Authentication (who you are) and Authorization (what you are allowed to see) by manipulating URL parameters.

**Category:** Web Security / Vulnerability Analysis (IDOR)
**Difficulty:** Easy
**Time Spent:** 60 mins

---

## 🧠 Core Concepts Learned

### 1. What is IDOR? (The Coat Check Analogy)

- Imagine a coat check where you give your ticket (Number 42) and get your coat. If you ask for Number 43 and the attendant gives you someone else's coat without checking your identity, that's IDOR.
- In web terms: The website puts an ID in the URL (e.g., `?user_id=54`). If you change `54` to `55` and the site shows you user 55's data, the site has an IDOR vulnerability.

### 2. URL Parameters

- A web address (URL) can carry instructions.
- `http://MACHINE_IP/account.php?user_id=54`
- `user_id` is the **parameter name**, and `54` is the **value**. The website uses this to decide which data to fetch from the database.

### 3. Authentication vs. Authorization (Crucial Difference)

- **Authentication (AuthN):** "Who are you?" (Proven by logging in with a password).
- **Authorization (AuthZ):** "Are you allowed to see *this specific* data?" (Proven by server-side checks).
- *The Flaw:* The Gazette portal checked if McSkidy was logged in (Authentication), but it did **not** check if account ID `1` belonged to her (Authorization).

### 4. Enumeration in IDOR

- Attackers write scripts to automatically change the ID (e.g., `1, 2, 3, 4... 10000`) and scrape the data. This can dump a massive database in minutes.

---

## 🕵️ Investigation Walkthrough

### The Scenario

The GET Bandits are exploiting the Gazette portal. McSkidy logged in with her credentials (`mcskidy:h0meAl0ne2026`) to investigate.

### Steps Taken

1. **Logging In:** Logged in as McSkidy. The URL showed `?user_id=54`.
2. **Testing the Theory:** Changed the URL parameter from `54` to another number (e.g., `55`). The page loaded another user's private account details (name, address, notes).
3. **Reconnaissance (Enumeration):** Started trying lower numbers. Realized account numbers are sequential, so lower numbers mean older accounts.
4. **Finding the Target:** Navigated to `user_id=1`. This belonged to the **Head of Security** for the Gazette.
5. **The Payoff:** Read the Head of Security's private notes, which contained a flag and secrets about Wareville.

### The Flag

**Flag:** `THM{n3v3r_ch3ck3d_th3_t1ck3t}`

---

## 💡 Key Takeaways

- **Never trust user input:** Any parameter in the URL (or HTTP requests) can be manipulated by a user.
- **Server-side Authorization is mandatory:** The server must verify that the logged-in user owns the resource they are requesting, on *every single request*.
- **Hiding is not fixing:** Just changing the ID from `54` to a random long string doesn't fix IDOR if there are no proper authorization checks in place.
