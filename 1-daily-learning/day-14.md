# Daily Learning Log — Day 14

**Date:** 2026-12-14
**Platform:** TryHackMe
**Day:** Day 14
**Total Rooms Completed Today:** 3
**Current Streak:** 14 Days 🔥

---

## 🕐 Today's Activities Overview

| Time | Room | Category | Status |
| :--- | :--- | :--- | :--- |
| Afternoon | Data Representation | Pre Security / Fundamentals | ✅ Completed |
| Afternoon | Data Encoding | Pre Security / Fundamentals | ✅ Completed |
| Night (10 PM) | AoC 2026 — Day 14: The Pickpocket | Malware / Security Awareness | ✅ Completed |

---

## 1️⃣ Pre Security: Data Representation

### What I Learned

1. **Number Systems:** Decimal (base-10), Binary (base-2), Hexadecimal (base-16).
2. **Conversions:**
   - Binary to Decimal (multiply by powers of 2)
   - Hex to Decimal (multiply by powers of 16)
   - 4 bits = 1 hexadecimal digit
3. **RGB Colors:** Represented as Hex (`#FFFFFF` = Red, Green, Blue bytes).

### Practical Answers

- Hexadecimal FF in binary? → **`1111 1111`**
- Hexadecimal AB in decimal? → **`171`** (10×16 + 11)
- Hexadecimal FFFFFF in decimal (rounded to nearest million)? → **`17 Million`** (exact: 16,777,215)

### Tools Used

- TryHackMe built-in Color Decoder

---

## 2️⃣ Pre Security: Data Encoding (ASCII & Unicode)

### What I Learned

1. **ASCII:** 7-bit encoding (0-127) for English text. 'A' = 65 (Decimal) / 0x41 (Hex).
2. **Control Characters:** 0-31 & 127 are non-printable (e.g., 10 = LF, 7 = BEL).
3. **ISO-8859 Standards:** Extended ASCII for European languages (Latin-1, Latin-2).
4. **Unicode & UTF:**
   - **UTF-8:** 1-4 bytes (variable, web standard)
   - **UTF-16:** 2 or 4 bytes (uses surrogate pairs for emojis)
   - **UTF-32:** Fixed 4 bytes (simple but wasteful)

### Practical Answers

**ASCII Task:**

- Decimal ASCII code for '@'? → **`64`**
- Character for ASCII 35? → **`#`**
- Abbreviated name for control character 7? → **`BEL`**

**Unicode Task:**

- UTF-32 encoding of 😌? → **`U+0001F60C`**
- UTF-16 encoding of シ? → **`U+30B7`**
- Character for U+2615? → **`☕`**
- Character for U+2658? → **`♘`**

### Tools Used

- TryHackMe ASCII/Unicode Encoder

---

## 3️⃣ AoC 2026 — Day 14: The Pickpocket

### What I Learned

1. **Malware Definition:** Malicious Software — built to harm systems/data.
2. **Malware Types:** Virus, Worm, Trojan, Ransomware, Spyware/Info Stealer, Adware.
3. **How Info Stealers Work:**
   - Disguised as "free" or cracked software
   - Runs silently as the user
   - Reads browser's `Login Data` file
   - Uses decryption key stored on the **same computer**
   - Exfiltrates all saved passwords in plain text
4. **Why Password Manager Defeats It:** Vault requires Master Password (in user's head), so stolen vault = locked box.

### Practical Answers

- What is "malware" short for? → **`Malicious Software`**
- Malware pretending to be safe? → **`Trojan`**
- Malware that quietly watches/steals? → **`Spyware`**
- What to use instead of browser for passwords? → **`Password Manager`**
- "Two-step verification" habit? → **`Multi-Factor Authentication`**
- Key that unlocks browser passwords is on the same [ ? ] → **`Computer`**
- Cracked software safe? → **`Nay`**
- Flag hidden in stolen logins? → **`THM{y0ur_br0ws3r_sp1lls_secr3ts}`**
- What did the tool steal from the password manager vault? → **`Nothing`**

### 🧪 Hands-On Lab Commands

```bash
cd ~/recovered-tool
ls
./peek-passwords.sh
./peek-passwords.sh --target vault
