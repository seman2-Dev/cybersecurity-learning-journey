# 🎄 Advent of Cyber 2026 — Day 17: Unwrap the Evidence

**Category:** Digital Forensics / File Analysis / SOC
**Difficulty:** Medium
**Date Completed:** 2026-12-17
**Room Link:** [Advent of Cyber 2026](https://tryhackme.com/room/adventofcyber2026)

---

## 🎯 Room Overview

A digital forensics challenge where a corrupted evidence file (`grid_dump`) left by the GET Bandits must be repaired, analyzed, and mined for hidden metadata and concealed data. Teaches magic-byte identification, file header repair, EXIF analysis, and carving hidden archives embedded in images.

---

## 🧠 Key Concepts Learned

- **File extensions are only labels** — true type depends on **magic bytes / file signatures**:
  - JPEG: `FF D8 FF`
  - PNG: `89 50 4E 47`
  - PDF: `25 50 44 46`
  - ZIP: `50 4B 03 04`
- Corrupted headers can be repaired without losing data (`xxd` + `hexedit`).
- `file` identifies type from content, not extension.
- `exiftool` reveals date/time, GPS, device info.
- GPS in DMS format → convert to decimal for mapping (`lat, lon`; West/South = minus).
- `strings` extracts readable text (passwords, filenames, notes).
- `binwalk` detects embedded files; trust its **DESCRIPTION** column.
- Data hidden after normal file structure (appended archive).
- `unzip -P <password> <file>` extracts password-protected hidden archives.

---

## 🕵️ Practical Answers

### Task 1 – Introduction

- Lab deployed. No answer required.

### Task 2 – Bringing the Evidence Back to Life

- Initial `file grid_dump`: `data`
- True file type: **JPEG**
- Restored magic bytes: **`FF D8 FF`**
- Method: `xxd` → saw `JFIF`/`Exif` marker → `hexedit` restored first 3 bytes → renamed to `grid_dump.jpg`
- Operation name (from repaired image): **[FILL FROM LAB]**

### Task 3 – What the File Remembers

- Original date/time: **`2026:12:15 03:47:22`**
- GPS decimal: **`51.507400, -0.127800`**
- City: **London**
- Commands: `exiftool grid_dump.jpg`, `exiftool -DateTimeOriginal -GPSPosition grid_dump.jpg`, `exiftool -c "%.6f" -GPSPosition grid_dump.jpg`

### Task 4 – The Bandits' Hidden Stash

- Hidden password (`strings`): **`bl4ck0ut`**
- Hidden file type (`binwalk`): **Zip archive**
- Extraction: `unzip -P bl4ck0ut grid_dump.jpg`
- Recovered note: **`orders.txt`**
- Control server IP: **[FILL FROM LAB — cat orders.txt]**
- What must be disabled: **[FILL FROM LAB — cat orders.txt]**

---

## 🛠️ Commands & Steps Used

| # | Command | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `file grid_dump` | Detected as `data` (corrupted header) |
| 2 | `xxd grid_dump \| head` | Raw hex view; saw `JFIF`/`Exif` marker |
| 3 | `hexedit grid_dump` | Restored first 3 bytes to `FF D8 FF` |
| 4 | `mv grid_dump grid_dump.jpg` | Renamed to true file type |
| 5 | `xdg-open grid_dump.jpg` | View image; operation name = `[FILL FROM LAB]` |
| 6 | `exiftool grid_dump.jpg` | Full metadata (date, GPS, device) |
| 7 | `exiftool -DateTimeOriginal -GPSPosition grid_dump.jpg` | Date `2026:12:15 03:47:22` |
| 8 | `exiftool -c "%.6f" -GPSPosition grid_dump.jpg` | GPS `51.507400, -0.127800` → London |
| 9 | `strings grid_dump.jpg \| grep -i pass` | Hidden password = `bl4ck0ut` |
| 10 | `binwalk grid_dump.jpg` | Embedded file: **Zip archive** |
| 11 | `unzip -P bl4ck0ut grid_dump.jpg` | Extract hidden `orders.txt` |
| 12 | `cat orders.txt` | C2 IP = `[FILL FROM LAB]`; Disable = `[FILL FROM LAB]` |

---

## 🛠️ Tools Used

- `file`, `xxd`, `hexedit`, `exiftool`, `strings`, `binwalk`, `unzip`, `cat`, `xdg-open`

---

## 💡 SOC Analyst Perspective (Key Takeaways)

- **File triage:** Never trust file extensions. Magic-byte inspection is essential for suspicious attachments/malware.
- **Evidence repair:** Corrupted files may still contain valuable evidence — byte-level repair restores analyzability.
- **Metadata analysis:** EXIF establishes timelines, geolocation, and device attribution (IR, insider threat, fraud).
- **Hidden data detection:** Attackers hide archives/scripts inside images — `strings` + `binwalk` are fast triage tools.
- **Password-protected payloads:** Common staging/exfiltration technique — look for nearby passwords + `unzip -P`.
- **IOC extraction:** Recovered notes give C2 IPs and instructions → actionable IOCs for blocking/hunting.
- **Evidence handling:** Document every step, preserve originals, record hashes.
