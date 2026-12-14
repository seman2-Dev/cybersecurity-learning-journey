# 📅 Advent of Cyber 2026 - Day 5: Open House

## 🎯 Room Overview

**Goal:** Learn the basics of OSINT (Open Source Intelligence). Discover how attackers gather information from public sources (like staff pages and metadata) to craft highly targeted phishing emails without ever "hacking" into a system.

**Category:** OSINT / Reconnaissance / Information Gathering
**Difficulty:** Easy
**Time Spent:** 60 mins

---

## 🧠 Core Concepts Learned

### 1. OSINT (Open Source Intelligence)

- Gathering information from publicly available sources (no hacking required).
- It's the first step in an attacker's playbook: reading and doing homework.
- Examples: Reading staff pages, checking public forums, finding email formats.

### 2. The Power of `robots.txt`

- A file placed at the root of a website (e.g., `http://MACHINE_IP/robots.txt`).
- Meant to tell search engine crawlers which pages *not* to index.
- **Security Flaw:** It is publicly accessible! Attackers read `robots.txt` to find hidden directories (using the `Disallow:` directive) that the site owner didn't want people to find.

### 3. File Metadata

- Every file contains hidden data about itself.
- A PDF or Word document often contains the **Author's username**, software used to create it, and creation dates.
- **Tool Used:** `exiftool` in Linux to extract this hidden information.

### 4. Username Enumeration

- People reuse usernames across multiple platforms (social media, forums, work).
- Once an attacker finds a username (e.g., in a PDF's metadata), they can search for it online.
- Tools like **Sherlock** or **WhatsMyName** automate searching a username across hundreds of sites.

---

## 🕵️ Investigation Walkthrough

### The Scenario

McSkidy investigates how the people of Wareville were targeted with personalized phishing emails. The answer: OSINT. I used the AttackBox to investigate a local newspaper website (Wareville Gazette).

### Steps Taken

1. **Staff Page Recon:** Browsed the "Our Team" page on the Gazette website. Identified the email format used by the company (e.g., `firstname.lastname@gazette.thm`).
2. **Finding the Hidden Door:** Navigated to `http://MACHINE_IP/robots.txt`. Found a `Disallow:` path pointing to an unlinked directory.
3. **Downloading the Target:** Accessed the hidden path and found an Annual Report PDF. Downloaded it to the AttackBox.
4. **Extracting Metadata:** Opened the terminal and ran:
    `exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf`
    *Result:* Found a hidden username in the `Author` field of the PDF metadata.
5. **Connecting the Dots:** Used the found username to search the Gazette website. Found the staff member's real name, job title, and personal bio on the hidden page.

---

## 💡 Key Takeaways

- **Attackers don't always "hack" in; sometimes they just log in.** OSINT is the ultimate pre-attack weapon.
- **Sanitize your files:** Always strip metadata from public documents before uploading them (use tools like `exiftool` or document properties settings).
- **`robots.txt` is not a security control:** Never rely on it to hide sensitive pages. Use proper authentication and authorization.
- **Username reuse is dangerous:** It makes it incredibly easy for attackers to build a complete profile of a target.

*(Note: Exact questions and answers from the room are omitted from this portfolio document for ethical guidelines).*
