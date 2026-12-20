# Daily Learning Log — Day 19

**Date:** 2026-12-20
**Platform:** TryHackMe
**Day:** Day 19
**Rooms Completed Today:** 10 🔥
**Current Streak:** 19 Days

---

## 🕐 Today's Activities

| # | Room | Category | Status |
| :-: | :--- | :--- | :--- |
| 1 | AoC Day 19: Battle Plan | SOC / Authorised Testing | ✅ |
| 2 | Security Engineer Intro | SOC / Security Engineering | ✅ |
| 3 | Security Principles | Security Fundamentals | ✅ |
| 4 | Flip | Web Security / Crypto | ✅ |
| 5 | Friday Overtime | SOC / CTI | ✅ |
| 6 | Basic Malware RE | Malware RE / Static Analysis | ✅ |
| 7 | Classic Passwd | RE / Auth Bypass | ✅ |
| 8 | Phantom Fob | Hardware / CAN Bus | ✅ |
| 9 | Security Analyst Intro | SOC Intro | ✅ |
| 10 | SQ2: Box Office | File Forensics / Stego | ✅ |

*(Homemade / AoC Day 18 — আগেই 2026-12-18-এ ডকুমেন্টেড; ডুপ্লিকেট)*

---

## 🎯 What I Learned (নতুন ৫টি রুম)

### 6. Basic Malware RE (Static Analysis)

- **Static analysis** — execute না করে malware বিশ্লেষণ।
- `strings` → plaintext flags/IOC।
- **Ghidra** → `entry` function বিশ্লেষণ।
- **MD5 routine** — কোন input থেকে hash তৈরি হয় (flag itself)।
- **Stack strings** — `local_2c = 'F'` ইত্যাদি assignment থেকে flag জোড়া।
- **Resource strings** — `LoadStringA`, resource ID `0x110` / `272`।

### 7. Classic Passwd (ltrace)

- `ltrace` → `strcmp` ইন্টারসেপ্ট করে সঠিক username বের করা: `AGB6js5d9dkG7`।
- Enter করে flag: `THM{65235128496}`।

### 8. Phantom Fob (CAN Bus)

- **CAN bus** = গাড়ির internal broadcast network।
- Fob-এ Lock + Horn আছে, Unlock নেই; code প্রতি সেকেন্ডে বদলায় (replay অসম্ভব)।
- **Forging** — message structure reverse engineer করে Unlock message বানানো।
- Flag: `THM{C4r_H4cking_is_kind4_c00l}`

### 9. Security Analyst Intro

- SOC roles: **Analyst** (first line), **Engineer** (tools), **Manager**, **Incident Responder**।
- Triage: high-severity first; shift handover context।
- **IP reputation** — threat score, Tor exit node, prior reports।
- Escalation note-এ **evidence** দাও (Frankfurt geolocation নয়—Tor exit node-এর location)।
- False positive: change ticket/known issue correlate।
- Practical workflow: critical alert → copy IP → IP Hunter → escalate → firewall block।
- Flags: `THM{journal_reviewed}`, `THM{until-we-meet-again}`
- Malicious IP: `221.181.185.159` (SSH brute force)

### 10. SQ2: Box Office (SideQuest)

- Video message file-এ hidden code; flag format `ABC-DEFGH`।
- Objective: file forensics / stego — শুধু video file scope-এ।
- Answer discussed: `BCA-BGHCD` (ল্যাবে verify করো)।

---

## 🧪 Practical Answers Summary (নতুন ৫টি)

### Basic Malware RE

- Challenge 1: `FLAG{CAN-I-MAKE-IT-ANYMORE-OBVIOUS}`
- Challenge 2: `FLAG{STACK-STRINGS-ARE-BEST-STRINGS}`
- Challenge 3: `FLAG{RESOURCES-ARE-POPULAR-FOR-MALWARE}`
- Resource ID: `0x110` / `272` decimal

### Classic Passwd

- Username via `ltrace` `strcmp`: `AGB6js5d9dkG7`
- Flag: `THM{65235128496}`

### Phantom Fob

- Flag: `THM{C4r_H4cking_is_kind4_c00l}`
- Technique: CAN message forging (replay নয়)

### Security Analyst Intro

- Task 1 (hack back?): `False`
- Task 2 flag: `THM{journal_reviewed}`
- Task 3 flag: `THM{until-we-meet-again}`
- Critical alert IP: `221.181.185.159`
- Tor exit node IP example: `185.220.101.47` (score 92/100)
- False alarm: `IT-4471` (password rotation caused failed logins)

### SQ2: Box Office

- Flag format: `ABC-DEFGH`
- Answer (verify in lab): `BCA-BGHCD`

---

## 🛠️ Tools Used Today

- TryHackMe Operation Board, VAPT Static Site, SOC Dashboard, IP Hunter, Firewall tab
- **strings**, **Ghidra** (malware RE)
- **ltrace** (binary auth bypass)
- **Netcat**, **CyberChef**, **VirusTotal**, **sha1sum**
- **DocIntel**, Chromium
- CAN bus analysis tools *(Phantom Fob)* — `[FILL FROM LAB]`
- File forensics tool *(Box Office)* — `[FILL FROM LAB]`

---

## 💡 Key Takeaways

- **Static Analysis First:** `strings` + Ghidra = safe malware triage before sandbox detonation।
- **Auth at Binary Level:** `ltrace` reveals auth logic in seconds।
- **CAN Bus:** Replay-resistant codes → forging is the real threat for automotive defense।
- **SOC Triage Framework:** severity → context → evidence → escalate/block/FP।
- **False Positive Discipline:** change tickets correlate না করলে alert fatigue।
- **Scope & Evidence:** Battle Plan-এর `Stop Condition` ও `Evidence`—সব রুমে অনুসরণীয়।

---

## 📚 Documentation Files Created/Updated

- `2-tryhackme-rooms/02-soc-and-blue-team/security-analyst-intro.md`
- `2-tryhackme-rooms/02-soc-and-blue-team/basic-malware-re.md`
- `2-tryhackme-rooms/03-web-security/flip.md`
- `2-tryhackme-rooms/03-web-security/classic-passwd.md`
- `2-tryhackme-rooms/05-hardware-and-forensics/phantom-fob.md`
- `2-tryhackme-rooms/05-hardware-and-forensics/sq2-box-office.md`
- `2-tryhackme-rooms/04-advent-of-cyber-2026/AoC-Day19-Battle-Plan.md`

---

## ✅ Progress Checklist

- [x] 10 rooms completed today
- [x] All notes documented
- [x] Commands & Steps tables added
- [x] Daily log updated
- [ ] Git push
