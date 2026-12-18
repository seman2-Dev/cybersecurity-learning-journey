# Daily Learning Log — Day 17

**Date:** 2026-12-17
**Platform:** TryHackMe
**Day:** Day 17
**Current Streak:** 17 Days 🔥

---

## 🕐 Today's Activities

| Room | Category | Status |
| :--- | :--- | :--- |
| Phishing Analysis Fundamentals | SOC / Email Security | ✅ Completed |
| Windows Basics | OS / Windows Fundamentals | ✅ Completed |
| Enumeration & Brute Force | Web Security / Authentication | ✅ Completed |
| AoC Day 16: Footprints in the Snow (Q5 fixed → `2026-07-28 10:27:29`) | Linux Log Analysis / SSH | ✅ Completed |
| AoC Day 17: Unwrap the Evidence | Digital Forensics / File Analysis | ✅ Completed |

---

## 🎯 What I Learned (Additions)

### AoC Day 16 — SSH Brute-Force Investigation

- Analysed `/var/log/auth.log.1` for `Failed password`, `invalid user`, `Accepted password`.
- Found attacker IP `192.168.130.54`, targeted users `it-admin, it-backup, it-support`, real account `it-support`.
- First cracked password: `2026-07-28 10:27:29` (earlier than the interactive login at 10:34:00).

### AoC Day 17 — Unwrap the Evidence (Digital Forensics)

- Magic bytes repair of corrupted JPEG (`FF D8 FF`) with `xxd` + `hexedit`.
- EXIF: date `2026:12:15 03:47:22`, GPS `51.507400, -0.127800` → **London**.
- `strings` found password `bl4ck0ut`; `binwalk` detected embedded Zip; `unzip -P` extracted `orders.txt`.

---

## 🛠️ Tools Used Today

- `file`, `xxd`, `hexedit`, `exiftool`, `strings`, `binwalk`, `unzip`
- MXToolbox, CyberChef, VirusTotal, URLScan.io
- Windows Server 2019 Lab, Burp Suite, ffuf/Hydra, SecLists

---

## 💡 Key Takeaways

- PCAP/log forensics + file forensics = core SOC/DFIR skills.
- Trust magic bytes and binwalk DESCRIPTION, not filenames.
- Metadata and hidden archives can carry IOCs (C2 IPs, instructions).

---

## ✅ Progress Checklist

- [x] 3 standard rooms documented
- [x] AoC Day 16 completed & corrected
- [x] AoC Day 17 completed
- [x] Daily log updated
- [ ] Git push
