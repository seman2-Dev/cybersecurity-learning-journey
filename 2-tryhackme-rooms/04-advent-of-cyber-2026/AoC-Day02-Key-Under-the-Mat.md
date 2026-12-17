# 🎄 Advent of Cyber 2026 — Day 02: Key Under the Mat

**Category:** Password Security / Authentication / Security Awareness
**Difficulty:** Easy
**Date Completed:** December 2026
**Time Spent:** ~30 mins
**Room Link:** [Advent of Cyber 2026](https://tryhackme.com/room/adventofcyber2026)

---

## 🎯 Room Overview

Save Wareville from weak passwords by understanding what makes a password weak, how attackers crack them (Brute Force, Dictionary, Credential Stuffing), and how to create strong passwords. The elves left weak passwords on their accounts, putting Wareville at risk. My task was to analyze the password policies and identify why certain passwords were weak.

---

## 🧠 Core Concepts Learned

### 1. What Makes a Password Weak?

Humans naturally gravitate towards shortcuts and familiar patterns, making passwords easy to guess:

- **Keyboard patterns:** e.g., `qwerty`, `tyuiop` (*Keyboard walk pattern*).
- **Personal data:** Names, birth years, pet names (`sarah1990`, `Fluffy99`).
- **Dictionary words:** Common phrases or simple words (`password`, `iloveyou`).
- **Password reuse:** Using the same password across multiple services.
- **Poor storage:** Storing passwords in plain text or unencrypted files.

### 2. How Attackers Get Passwords (Attack Vectors)

| Attack Type | How It Works | What It Exploits |
| :--- | :--- | :--- |
| **Brute Force** | Tries every possible character combination systematically. | Short passwords with limited variety. |
| **Dictionary Attack** | Tests a pre-built list of common words and leaked passwords. | Dictionary words and predictable patterns. |
| **Credential Stuffing** | Reuses stolen username/password pairs across multiple services. | Password reuse. |

*Note: A password like `123456` is cracked via brute force in under a second. If `snowflake123` is reused on multiple sites, one breach compromises all accounts via credential stuffing.*

### 3. Best Practices for Password Management

- Use long, complex passwords/passphrases (**Length** is the most important factor, surpassing complexity).
- Never reuse passwords across different services.
- Use a **Password Manager** to store and generate strong passwords.
- Enable **Multi-Factor Authentication (MFA)** everywhere possible.

---

## 🕵️ Investigation Walkthrough & Practical Answers

### Questions & Answers

1. **Q:** Which attacker technique reuses the same leaked password across multiple services?
   **A:** `Credential Stuffing`
2. **Q:** What is the name of the error users make when they create passwords such as `qwerty`, `tyuiop`?
   **A:** `Keyboard walk pattern`
3. **Q:** What is the most important best practice for password security?
   **A:** `Length`

### Practical Activity

- Analyzed 20 different passwords using the in-room simulator to determine if they would survive or be cracked based on length, dictionary words, and predictability.
- Successfully identified the weak patterns used by the elves.

### 🚩 Flags Captured

- `THM{Ch3ckl1st_B34ts_H4ck3rs}`
- `THM{Y0ur_P0st5_4r3_Clu35}`
- `THM{MFA_St0ps_Br34ch3s}`

---

## 🛠️ Tools Used

- Password Security Analyzer (In-room simulation)
- Web Browser

---

## 💡 Key Takeaways & SOC Analyst Perspective

- **The "Hack" is often just a Login:** Attackers don't always "hack" in; they often just log in using leaked or weak credentials. A password is only as strong as its weakest trait.
- **Detection Use-Cases:** Understanding how attackers crack passwords helps SOC analysts enforce better policies. Key detection alerts include:
  - Spikes in **failed logins** (indicates Brute Force / Dictionary attacks).
  - Logins from **new geographical locations** using valid credentials (indicates Credential Stuffing).
- **Defense in Depth:** Enforce MFA (`THM{MFA_St0ps_Br34ch3s}`), deploy password managers, and monitor authentication logs continuously.
