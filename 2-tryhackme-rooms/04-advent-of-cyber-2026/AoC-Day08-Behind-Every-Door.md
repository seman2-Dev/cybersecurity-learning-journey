# 📅 Advent of Cyber 2026 - Day 8: Behind Every Door

## 🎯 Room Overview

**Goal:** Learn how to find hidden web directories and files using **Gobuster**. Understand the concept of directory brute-forcing and how attackers discover sensitive pages (like admin panels or backups) that are not linked on the main website.

**Category:** Web Enumeration / Red Teaming
**Difficulty:** Easy
**Time Spent:** 25 mins

---

## 🧠 Core Concepts Learned

### 1. What is a Hidden Folder?

- A website is made up of folders and files on a web server.
- Just like a filing cabinet, not every folder is linked to the homepage.
- Examples of hidden doors: Admin login pages, backup files, configuration files, or developer folders.
- **Security through obscurity:** Just because a folder is not linked anywhere doesn't mean it's secure. If you type the URL directly, it will open (like a supply closet with no label).

### 2. Directory Brute-Forcing

- Manually guessing directory names (e.g., `/admin`, `/backup`) is slow.
- **Directory Brute-forcing** uses a tool to automatically try thousands of common directory/file names in seconds.

### 3. Dictionary Attack vs. Pure Brute-Force

- **Dictionary Attack (Wordlist):** Uses a pre-built list of common names (e.g., `admin`, `login`, `images`). It is fast, efficient, and what Gobuster uses by default.
- **Pure Brute-Force:** Tries every possible character combination (e.g., `0000` to `9999` on a lock). It is slow and exhaustive but guarantees finding it if given enough time.
- **Tool Used:** `Gobuster` (A command-line tool used to brute-force URIs, DNS subdomains, etc.).

---

## 🕵️ Investigation Walkthrough

### The Scenario

The GET Bandits are using automated tools to find hidden doors on the Wareville Gazette's website. I learned how to use the same techniques to discover unlinked directories.

### Steps Taken (Conceptual)

1. **Understanding the Target:** The Gazette website has visible pages, but likely has a hidden `/admin` or `/backup` folder.
2. **Using Gobuster:** To find these, we would use a command like:
    `gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt`
    - `dir`: Tells Gobuster to look for directories.
    - `-u`: The target URL.
    - `-w`: The path to the wordlist (dictionary).
3. **Analyzing Results:** Gobuster will spit out HTTP status codes (like `200 OK` for found folders, `301 Moved Permanently` for redirects, or `404 Not Found`). The ones returning `200 OK` are the unlinked "doors" we can open.

---

## 💡 Key Takeaways

- **Always hide your secrets properly:** Don't rely on hiding a directory (obscurity) to protect it. Use strong authentication and authorization.
- **Enumeration is key:** Before attacking a web app, directory brute-forcing reveals the attack surface (e.g., an old, unpatched backup folder).
- **Gobuster is a must-know tool:** It's a standard tool for web enumeration and is essential for both attackers (Red Team) and defenders (SOC) to understand how vulnerabilities are discovered.
