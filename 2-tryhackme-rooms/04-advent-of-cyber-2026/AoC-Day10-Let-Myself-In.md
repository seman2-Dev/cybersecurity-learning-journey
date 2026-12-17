# 📅 Advent of Cyber 2026 - Day 10: Let Myself In

**Merged AoC File** — combined from `sql-injection-aoc2026.md` and `AoC-Day10-Let-Myself-In.md`

## 🎯 Room Overview

**Goal:** Learn how attackers use **SQL Injection (SQLi)** to bypass login screens (Authentication Bypass). Understand the mechanics of a SQL query, how to inject payloads like `' OR 1=1 --`, and how to prevent this vulnerability using Parameterized Queries.

**Category:** Web Security / SQL Injection / Authentication Bypass  
**Difficulty:** Easy  
**Time Spent:** 20 mins  
**Date Completed:** 2026-12-10  
**Room Link:** <https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp>

In this Advent of Cyber challenge, you investigate the Bank of Wareville admin portal and exploit a classic SQL Injection vulnerability to bypass authentication and access the admin dashboard.

---

## 🧠 Core Concepts Learned

### 1. What is an Authentication Bypass?

- It is any trick that gets an attacker through a login screen without valid credentials.
- It's highly sought after by attackers because slipping past a login often grants admin access.
- Broken Authentication is a top category in the OWASP Top 10.

### 2. What is SQL Injection (SQLi)?

- **SQL Injection (SQLi):** Allows an attacker to manipulate backend SQL queries via unsanitized user input.
- Web apps use databases to store data (usernames, passwords) and use **SQL (Structured Query Language)** to talk to them.
- **The Flaw:** When an app takes user input and drops it directly into a SQL query without sanitizing it, the user can inject their own SQL commands.
- **Example SQL Query:** `SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';`
- **Query Concatenation Risk:** The interactive query preview showed how raw string concatenation (`"SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"`) allows injection.

### 3. Anatomy of a SQLi Payload (`' OR 1=1 --`)

If we type `' OR 1=1 --` into the username field, the query becomes:
`SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';`

- **`'`**: Closes the username string early, leaving it empty.
- **`OR 1=1`**: A tautology (always true). Joining it with OR makes the whole condition true, regardless of the username or password.
- **`--`**: A SQL comment. It tells the database to ignore everything after it, which successfully skips the password check entirely.

### 4. How to Prevent SQLi: Parameterized Queries

- Also known as **Prepared Statements**.
- **Defense - Parameterised Queries:** Using prepared statements/parameterised queries ensures user input is treated strictly as data, never executable code.
- It separates the SQL code from the user input. The database treats the input strictly as **data**, never as executable code.
- Even if a user types `' OR 1=1 --`, the database just treats it as a weird, literal username string.

---

## 🕵️ Investigation Walkthrough

### The Scenario

The GET Bandits bypassed the Bank of Wareville's login using SQL injection. I used the same technique on an interactive login portal that had a "Query Preview" panel to see exactly how the backend query was being built in real-time.

### Steps Taken

1. **Analyzed the Input:** Typed a normal username and password to see how the SQL query looked in the preview panel.
2. **Crafted the Payload:** Used the tautology technique to break the logic.
3. **Executed the Attack:** Entered `' OR 1=1 --` into the username field.
4. **Bypassed the Login:** The query returned all rows in the database (because `1=1` is always true). The app assumed the login was successful and logged me in as the first user (admin).
5. **The Payoff:** Accessed the admin dashboard, found the flag, and discovered the GET Bandits' Operation Files.

---

## ✅ Practical Answers / Notes

- Type of vulnerability: `SQL Injection`
- Payload for Username field: `' OR 1=1 --` (note the leading single quote; Password left blank)
- Flag displayed on admin dashboard after bypassing login: `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` (obtained dynamically on admin dashboard)
- Type of SQL query defense treating input as data: `Parameterised Queries`
- SQL sequence to ignore rest of line: `Comment` (`--`)

### The Flag

**Flag:** `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`

---

## 🛠️ Tools Used

- Web Browser
- Interactive Bank of Wareville Login Portal & Query Preview

---

## 💡 Key Takeaways

- **Never trust user input:** User input should always be sanitized or, better yet, bound using parameterized queries.
- **The power of a single quote:** A simple `'` can break the entire logic of a database if not handled properly.
- **Defense:** Developers must use Prepared Statements/Parameterized Queries to ensure input is treated as data, not code.

### SOC Analyst Perspective

SOC analysts frequently see SQLi attempts in WAF and web server logs (e.g., `' OR 1=1`, `--`, `UNION SELECT`). Understanding how SQLi works helps analysts detect suspicious parameters, correlate web logs with database errors, and recommend remediation such as parameterised queries and input validation.
