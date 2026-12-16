# 🎄 Advent of Cyber 2026 — Day 14: The Pickpocket

**Category:** Malware Analysis / Security Awareness / Endpoint Security
**Difficulty:** Easy
**Date Completed:** December 14, 2026
**Time Spent:** ~30 mins
**Room Link:** [Advent of Cyber 2026](https://tryhackme.com/room/adventofcyber2026)

---

## 🎯 Room Overview

During "Blackout" week in Wareville, McSkidy discovers a tiny, quiet background program left by the GET Bandits (Echo and Techo). The program is an **Info Stealer** that silently lifted saved passwords from web browsers across town. This room focuses on malware awareness, how browser credential theft works under the hood, and the three core habits that stop it cold.

---

## 🧠 Core Concepts Learned

### 1. What is Malware & Common Myths

**Malware** is short for **Malicious Software**—a program built to harm your computer, data, or privacy. The most successful malware stays hidden and keeps the system running normally.

- **Myth 1:** *"I'd know if my computer was infected."* → False. Good malware is silent.
- **Myth 2:** *"It only happens on dodgy websites."* → False. Trusted-looking downloads, ads, and email attachments carry it.
- **Myth 3:** *"Antivirus means I'm completely safe."* → False. AV is a safety net, not a force field. User habits matter.
- **Myth 4:** *"Only big companies are targeted."* → False. Everyday users are targeted for passwords and bank logins.

### 2. Main Types of Malware

| Type | Plain English Description | Everyday Analogy |
| :--- | :--- | :--- |
| **Virus** | Hides inside a file/program, spreads when run | A cold spreading when sharing things |
| **Worm** | Spreads by itself across a network | A weed spreading on its own |
| **Trojan** | Pretends to be safe so you open it | A gift box with something nasty inside |
| **Ransomware** | Locks files and demands payment | Burglar changing locks and charging for key |
| **Spyware / Info Stealer** | Quietly watches and steals data | A pickpocket going through your pockets |
| **Adware** | Buries you in ads and tracks activity | Endless junk mail |

### 3. How an Info Stealer Works (The Browser Jackpot)

1. **Delivery:** Disguised as "free" cracked software, fake download sites, malicious search ads, or email attachments.
2. **Execution:** Runs as the logged-in user.
3. **Credential Theft:** Browsers encrypt saved passwords in a `Login Data` file. However, the **decryption key is stored on the same computer** so the browser can auto-fill them. The info stealer simply asks the OS for that key just like the browser does and decrypts all passwords into plain text in seconds.
4. **Exfiltration:** Sends credentials to the attacker, who logs in as the victim.

### 4. Why a Password Manager Defeats It

- **Browser Storage:** Encrypted file + unlock key sit together on the machine → Stealer decrypts everything silently.
- **Password Manager Vault:** Also stored on the machine, but encryption requires a **Master Password** that exists only in the user's head and is typed manually each time. If stolen, the stealer only gets a locked box without the key.

---

## 🕵️ Investigation Walkthrough & Practical Answers

### Task 2: What Is Malware?

- What two words is "malware" short for? **`Malicious Software`**
- Which type of malware pretends to be something safe so that you'll open it? **`Trojan`**
- Which type of malware quietly watches and steals your data? **`Spyware`**

### Task 3: There's No Such Thing as Free Software

- What should you use instead of your browser to store your passwords? **`Password Manager`**
- Name of the security habit often called "two-step verification"? **`Multi-Factor Authentication`** (MFA)
- The key that unlocks scrambled browser passwords is kept on the same [ ? ] as the passwords: **`Computer`**
- Is a cracked copy of expensive software a safe way to save money? **`Nay`**

### Task 4: Catch It in the Act (Hands-on Lab)

**Commands Executed:**

```bash
cd ~/recovered-tool
ls
./peek-passwords.sh
./peek-passwords.sh --target vault
