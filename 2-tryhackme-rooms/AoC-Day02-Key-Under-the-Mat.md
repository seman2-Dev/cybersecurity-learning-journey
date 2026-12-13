# 📅 Advent of Cyber 2026 - Day 2: Key Under the Mat

## 🎯 Room Overview

**Goal:** Save Wareville from weak passwords by understanding what makes a password weak, how attackers crack them, and how to create strong ones.

**Category:** Password Security / Authentication
**Difficulty:** Easy
**Time Spent:** 30 mins

---

## 🧠 Core Concepts Learned

### 1. What Makes a Password Weak?

Humans naturally gravitate towards shortcuts and familiar patterns, which makes passwords easy to guess. Common errors include:

- **Keyboard patterns:** e.g., `qwerty`, `tyuiop` (Keyboard walk pattern).
- **Personal data:** e.g., Names, birth years, pet names (`sarah1990`, `Fluffy99`).
- **Dictionary words:** Common phrases or simple words (`password`, `iloveyou`).
- **Password reuse:** Using the same password across multiple services.
- **Poor storage:** Storing passwords in plain text or unencrypted files.

### 2. How Attackers Get Passwords (Attack Types)

| Attack Type | How It Works | What It Exploits |
| :--- | :--- | :--- |
| **Brute Force** | Tries every possible character combination systematically. | Short passwords with limited variety. |
| **Dictionary Attack** | Tests a pre-built list of common words and leaked passwords. | Dictionary words and predictable patterns. |
| **Credential Stuffing** | Reuses stolen username/password pairs across multiple services. | Password reuse. |

*Note: If a password like `123456` is used, brute force cracks it in under a second. If `snowflake123` is reused on multiple sites, one breach compromises all accounts via credential stuffing.*

### 3. Best Practices for Password Management

- Use long, complex passwords (passphrases are great).
- Never reuse passwords across different services.
- Use a **Password Manager** to store and generate strong passwords.
- Enable **Multi-Factor Authentication (MFA)** everywhere possible.

---

## 🕵️ Investigation Walkthrough

### Task Summary

The elves had left weak passwords on their accounts, putting Wareville at risk. My task was to analyze the password policies and identify why certain passwords were weak. I successfully identified the weak patterns used by the elves and learned how to secure their accounts.

### Questions & Answers

1. Which attacker technique reuses the same leaked password across multiple services?
   **Answer:** `Credential Stuffing`
2. What is the name of the error users make when they create passwords such as: qwerty, tyuiop?
   **Answer:** `Keyboard walk pattern`

---

## 💡 Key Takeaways

- A password is only as strong as its weakest trait.
- Attackers don't always "hack" in; they often just log in using leaked or weak credentials.
- Defense: Use a password manager, never reuse passwords, and always implement MFA.
