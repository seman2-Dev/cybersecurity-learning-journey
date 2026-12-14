# 📅 Advent of Cyber 2026 - Day 7: Home (Page) Alone

## 🎯 Room Overview

**Goal:** Learn how the web works by exploring the three pillars of web development: HTML, CSS, and JavaScript. Analyze the fake phishing page that tricked the town of Wareville.

**Category:** Web Fundamentals / Phishing Analysis
**Difficulty:** Easy
**Time Spent:** 30 mins

---

## 🧠 Core Concepts Learned

### 1. The Three Pillars of the Web

Every website you visit is built using three core languages:

* **HTML (HyperText Markup Language):** Defines the **structure** of the web page (text blocks, buttons, images). It uses tags like `<h1>`, `<p>`, and `<img>`.
* **CSS (Cascading Style Sheets):** Defines the **style** (colors, fonts, alignment). It uses rules like `h1 { color: red; }`. It makes the web look good.
* **JavaScript:** Adds **interactivity** (animations, pop-ups, dynamic content). Without it, pages are static.

### 2. Anatomy of a Phishing Page

- Phishing pages don't require complex hacking; they are often just simple HTML pages designed to look legitimate.
* Attackers use these pages to harvest sensitive information (like user roles, installed security software, and login credentials).
* **Investigation Tip:** Right-clicking a webpage and selecting "View Page Source" (or inspecting elements) allows analysts to see the raw HTML, CSS, and JavaScript behind the page.

---

## 🕵️ Investigation Walkthrough

### The Scenario

McSkidy found the fake website link (`https://tbfc-holiday-2026.thm/confirm`) that was sent in the phishing email. The attackers disabled the site, but McSkidy saved a local copy. I analyzed this copy to see how the trap was built.

### Steps Taken

1. **Viewing the Site:** Opened the local copy of the phishing page. It showed three tabs: the rendered page, the source code, and a hidden backend.
2. **Analyzing the Source Code:**
    * Looked at the HTML structure to see how the form was built.
    * Checked the CSS to find the background color hex code (`#f0f4f8`).
    * Understood that upon clicking "Confirm", the form was designed to send data (employee tools, security software, roles) to the attackers.
3. **Understanding the Motive:** The attackers weren't just trying to say "Merry Christmas"; they were doing reconnaissance to prepare for a larger attack on TBFC.

### Key Questions & Answers

1. *What language defines the structure of web pages and uses tags like `<p>`?*
    **Answer:** `HTML`
2. *In the demo site, what is the hex value of the page’s background?*
    **Answer:** `#f0f4f8` (Found in the CSS section)
3. *What language can be used for web page animation and interactivity?*
    **Answer:** `JavaScript`

---

## 💡 Key Takeaways

- **Don't trust the UI:** A website can look perfectly legitimate visually, but the underlying HTML/JS code might be malicious.
* **View Source is a superpower:** As a security professional, always inspect the source code of suspicious pages to see where forms are submitting data.
* **Knowledge of Web Tech is Essential:** Understanding HTML, CSS, and JS is foundational for Web Penetration Testing and investigating web-based attacks (like XSS or Phishing).
