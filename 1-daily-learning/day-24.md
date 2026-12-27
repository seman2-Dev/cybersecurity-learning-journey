# Daily Learning Log — Day 24

**Date:** 2026-12-25
**Platform:** TryHackMe — Advent of Cyber 2026
**Day:** Day 24
**Rooms Completed Today:** 1
**Current Streak:** 24 Days 🔥

---

## 🕐 Today's Activities

| Room | Category | Status |
| :--- | :--- | :--- |
| AoC 2026 — Day 24: Merry Christmas, Ya Filthy Animal | Capstone Review CTF (Phishing, Web, SOC, Cloud) | ✅ |

---

## 🎯 What I Learned — The Final Showdown Review

"Merry Christmas, Ya Filthy Animal" was the **capstone of Advent of Cyber 2026** — an interactive peg-board ("The Final Showdown") across **4 escape routes**, each reviewing one week of the event.

### Week 1 — The Phishing Pier

- **Metadata** (exiftool) — hidden info inside files (author, dates, GPS)
- `robots.txt` — public file telling crawlers not to index pages
- **Password length** is the single most important factor (plus master password for managers)
- **Lookalike domains** (`@wareviIle.thm` — capital `I` vs lowercase `l`)
- **Transformer** architecture — modern LLMs are built on it
- **Hallucination** — LLM output that sounds right but is wrong
- LLMs predict **the next token** at each step

### Week 2 — The Web Portal Tunnel

- **Gobuster `-w`** → wordlist of names to try
- **403 Forbidden** → found but locked
- **Base64** (`NTQ=`) is just a disguise — decoded instantly, doesn't fix IDOR
- **Authorisation** asks "are you allowed to have this specific thing?"
- `user_id` parameter → IDOR / account display
- **SQL Injection** + **Parameterised Queries (prepared statements)** defence
- **Race condition** — simultaneous requests hitting same resource
- **LLM Context Window** = system prompt + user message together
- One report should generate **one** investigation token

### Week 3 — The SOC Blind Spot

- GRID-TRAIN-01 called unapproved IP → heartbeat stopped → **Escalate for investigation**
- **Packet** = single envelope of data
- **Magic bytes (file signature)** = first bytes identifying file type
- SSH log: **`Accepted password`** = successful login
- **LOLBAS** — project cataloguing Windows LOLBins
- Laptop/server logs = **Host** log source
- **Living Off the Land (LotL)** — attackers abuse legitimate pre-installed tools instead of custom malware

### Week 4 — The Cloud Uplink

- Ordinary account → admin = **Vertical privilege escalation**
- **AWS Lambda** — serverless, on-demand code
- **AWS S3** — object storage in buckets
- Indirect prompt injection defence = **treat external content as data only + human confirmation for sensitive actions**
- **Port knocking** — hitting closed ports in a set order to open a hidden port
- Indirect prompt injection = malicious instruction hidden in external content (calendar/email)
- **UID 0** = **root**
- Nmap default = **the 1000 most common TCP ports**

---

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Open "The Final Showdown" via **View Site** | Start the Day 24 peg-board review game |
| 2 | Aim and Fire (`Space`/Enter/Click) at pegs | Clear pegs across 4 levels |
| 3 | Hit **A/B/C** labelled pegs every second shot | Answer randomized Week 1–4 questions |
| 4 | Answer bonus questions when out of balls | Regain balls, continue clearing |
| 5 | Clear **Level 1: Phishing Pier** | Locked escape route 1/4 |
| 6 | Clear **Level 2: Web Portal Tunnel** | Locked escape route 2/4 |
| 7 | Clear **Level 3: SOC Blind Spot** | Locked escape route 3/4 |
| 8 | Clear **Level 4: Cloud Uplink** | Locked escape route 4/4 → final flag |

---

## 🛠️ Tools Used

- TryHackMe web game ("The Final Showdown")
- Web browser

---

## 💡 Key Takeaways

- **Full-lifecycle recall:** Phishing → Web → SOC → Cloud — this capstone proves all 4 weeks of concepts can be applied rapidly.
- **Defence chains:** metadata analysis, prepared statements, magic bytes, host/network/cloud logs, IAM least privilege, and treating LLM content as data.
- **The whole AoC journey** (Days 1–24) forms a coherent SOC analyst toolkit: triage → investigate → exploit-understanding → defend → document.

---

## ✅ Progress Checklist

- [x] AoC Day 24 Capstone Completed
- [x] All 4 week reviews documented
- [x] Commands & Steps recorded
- [x] Daily log updated
- [ ] AoC Day 25 finale (pending — unlocks tonight)
- [ ] Git push
