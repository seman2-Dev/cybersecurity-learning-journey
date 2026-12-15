# Data Encoding (ASCII & Unicode)

**Category:** Pre Security / Fundamentals
**Date Completed:** 2026-12-15
**Room Link:** [TryHackMe - Data Encoding](https://tryhackme.com/room/dataencoding)

## Room Overview

Learned how computers represent text using character encoding standards like ASCII and Unicode (UTF-8, UTF-16, UTF-32). This is critical for web security and log analysis.

## Key Concepts Learned

1. **ASCII (American Standard Code for Information Interchange):**
   - Uses 7 bits (0-127) to represent English letters, digits, and basic punctuation.
   - Example: 'A' is 65 (Decimal) / 0x41 (Hex) / 01000001 (Binary).
   - **Control Characters:** 0-31 and 127 are non-printable (e.g., 10 is LF/New Line, 7 is BEL).

2. **Extended ASCII & ISO-8859:**
   - Added 8th bit (128-255) to support European languages (like ñ, ü).
   - Caused "Mojibake" (garbled text) when different standards (like Latin-1 vs Latin-2) clashed.

3. **Unicode & UTF (Universal Character Set):**
   - Assigns a unique code point to *every* character in every language and emojis (e.g., U+0041 for 'A').
   - **UTF-8:** Variable length (1 to 4 bytes). ASCII compatible. Most common on the web.
   - **UTF-16:** 2 or 4 bytes. Uses "surrogate pairs" for emojis.
   - **UTF-32:** Fixed length (exactly 4 bytes per character). Simple but wastes memory.

## Practical Answers

**Task 2: ASCII**

- ASCII code in decimal for '@'? **64**
- Character for ASCII code 35? **#** (Hash/Pound)
- Abbreviated name for control character 7? **BEL** (Bell)

**Task 3: Unicode**

- UTF-32 encoding of 😌? **U+0001F60C**
- UTF-16 encoding of シ? **U+30B7**
- Character for UTF-16 encoding U+2615? **☕** (Hot Beverage)
- Character for UTF-16 encoding U+2658? **♘** (White Chess Knight)

## Key Takeaways

- Cybersecurity analysts frequently decode Base64, Hex, and UTF-8 during malware analysis and phishing investigations.
- Always be aware of the encoding format when parsing logs or analyzing payloads to avoid missing hidden threats.
