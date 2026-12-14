# 📅 Advent of Cyber 2026 - Day 10: Let Myself In

## 🎯 Room Overview

**Goal:** Learn how attackers use **SQL Injection (SQLi)** to bypass login screens (Authentication Bypass). Understand the mechanics of a SQL query, how to inject payloads like `' OR 1=1 --`, and how to prevent this vulnerability using Parameterized Queries.

**Category:** Web Security / SQL Injection / Authentication Bypass
**Difficulty:** Easy
**Time Spent:** 20 mins

---

## 🧠 Core Concepts Learned

### 1. What is an Authentication Bypass?

- It is any trick that gets an attacker through a login screen without valid credentials.
- It's highly sought after by attackers because slipping past a login often grants admin access.
- Broken Authentication is a top category in the OWASP Top 10.

### 2. What is SQL Injection (SQLi)?

- Web apps use databases to store data (usernames, passwords) and use **SQL (Structured Query Language)** to talk to them.
- **The Flaw:** When an app takes user input and drops it directly into a SQL query without sanitizing it, the user can inject their own SQL commands.
- **Example SQL Query:** `SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';`

### 3. Anatomy of a SQLi Payload (`' OR 1=1 --`)

If we type `' OR 1=1 --` into the username field, the query becomes:
`SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';`

- **`'`**: Closes the username string early, leaving it empty.
- **`OR 1=1`**: A tautology (always true). Joining it with OR makes the whole condition true, regardless of the username or password.
- **`--`**: A SQL comment. It tells the database to ignore everything after it, which successfully skips the password check entirely.

### 4. How to Prevent SQLi: Parameterized Queries

- Also known as **Prepared Statements**.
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

### The Flag

**Flag:** `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`

---

## 💡 Key Takeaways

- **Never trust user input:** User input should always be sanitized or, better yet, bound using parameterized queries.
- **The power of a single quote:** A simple `'` can break the entire logic of a database if not handled properly.
- **Defense:** Developers must use Prepared Statements/Parameterized Queries to ensure input is treated as data, not code.
