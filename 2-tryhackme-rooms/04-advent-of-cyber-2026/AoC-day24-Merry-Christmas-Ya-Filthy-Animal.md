# Merry Christmas, Ya Filthy Animal (Advent of Cyber 2026 - Day 24)

**Category:** Security Awareness / Multi-Topic Review CTF (Phishing, Web, SOC, Cloud)
**Date Completed:** 2026-12-25
**Room Link:** [FILL FROM LAB]

## Room Overview

The final showdown of Advent of Cyber 2026 (Day 24), featuring an interactive peg-board game ("The Final Showdown") across four escape routes. Each level tests and reinforces key security concepts learned across the four weeks of Advent of Cyber.

## Key Concepts Learned

- **Week 1 (The Phishing Pier):** File metadata & `exiftool`, `robots.txt`, password strength (length & master password), lookalike domains, LLM basics (transformer architecture, next-token prediction, hallucination).
- **Week 2 (The Web Portal Tunnel):** Directory enumeration with Gobuster (`-w` wordlist), HTTP status codes (403 Forbidden), IDOR & Base64 obfuscation, Authentication vs. Authorization, SQL Injection & parameterised queries/prepared statements, race conditions, LLM context windows.
- **Week 3 (The SOC Blind Spot):** LOLBAS & Living Off the Land (LotL) techniques, log sources (Host vs. Network vs. Cloud), file magic bytes/signatures, SOC alert triage & escalation, network packets, SSH auth logs (`Accepted password`).
- **Week 4 (The Cloud Uplink):** Vertical vs. Horizontal privilege escalation, AWS Lambda, S3 bucket storage, indirect prompt injection defense, port knocking, Linux `root` (UID 0), Nmap default port scanning (top 1000 TCP ports).

## Practical Answers / Notes

- **Final Room Flag:** `[FILL FROM LAB]`

### Week 1 — The Phishing Pier

1. Hidden information stored inside a file (author, creation date, GPS): **B — Metadata**
2. Public file asking search engines not to index certain pages: **B — robots.txt**
3. Single most important thing to make a password stronger: **B — Make it longer**
4. Password manager master credential: **B — Your master password**
5. Tool on AttackBox to read a PDF's metadata: **B — exiftool**

- Lookalike domain (`@wareviIle.thm` with capital `I` instead of `l`): **C — A lookalike domain**

6. Architecture modern LLMs are built on: **C — The transformer**
2. When an LLM produces something that sounds correct but is wrong: **A — Hallucination**
3. Flag making `free` and `df` show human-readable units (MB/GB): **C — -h**
4. What an LLM predicts at each step: **B — The next token**

### Week 2 — The Web Portal Tunnel
 1. Gobuster `-w` flag points to: **C — The wordlist of names to try**
 2. HTTP status code 403 means: **C — Found but locked (forbidden)**
 3. Why Base64 (`NTQ=`) doesn't fix IDOR: **A — Base64 is just a disguise that can be decoded instantly**
 4. Check asking "are you allowed to have this specific thing?": **A — Authorisation**
 5. Address bar parameter deciding displayed account: **A — user_id**
 6. Vulnerability letting attacker manipulate DB query via input: **C — SQL injection**
 7. Defence treating input as data, not executable SQL: **A — Parameterised queries (prepared statements)**
 8. Investigation tokens one report should generate: **C — One**
 9. What is the "context window": **B — Everything the model can see at once — system prompt and user message together**
10. Vulnerability when multiple requests hit same resource simultaneously: **A — Race condition**

### Week 3 — The SOC Blind Spot
 1. GRID-TRAIN-01 contacted unapproved IP then heartbeat stopped — action: **C — Escalate for investigation**
 2. Single "envelope" of data sent across a network: **A — A packet**
 3. First few bytes identifying a file's real type: **C — Magic bytes (file signature)**
 4. Log entry showing successful SSH password login: **C — Accepted password**
 5. Project cataloguing Windows LOLBins: **A — LOLBAS**
 6. Logs from a laptop or server are which log source: **B — Host**
 7. "Living Off the Land" means: **C — Attackers abuse legitimate, pre-installed tools instead of custom malware**

### Week 4 — The Cloud Uplink
 1. Moving from ordinary account straight to admin: **B — Vertical privilege escalation**
 2. AWS service running small code on demand without server management: **B — Lambda**
 3. AWS service storing files as objects in buckets: **C — S3**
 4. Defence against indirect prompt injection: **A — Treat external content as data only and require human confirmation for sensitive actions**
 5. Port knocking: **B — Hitting closed ports in a set order to open a hidden port**
 6. Makes prompt injection "indirect": **B — Malicious instruction hidden in external content the LLM reads (calendar event/email)**
 7. All-powerful Linux account with UID 0: **B — root**
 8. By default, how many TCP ports Nmap scans: **C — The 1000 most common**

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Open "The Final Showdown" interactive site via View Site | Started Day 24 peg-board review game |
| 2 | Aim mouse/keyboard and Fire (`Space`/Enter/Click) at pegs | Cleared pegs across 4 levels |
| 3 | Hit A/B/C labelled pegs on every second shot | Answered Week 1–4 randomized security review questions |
| 4 | Answer bonus questions when out of balls | Regained balls to continue clearing boards |
| 5 | Clear Level 1: The Phishing Pier (Week 1) | Locked escape route 1/4 |
| 6 | Clear Level 2: The Web Portal Tunnel (Week 2) | Locked escape route 2/4 |
| 7 | Clear Level 3: The SOC Blind Spot (Week 3) | Locked escape route 3/4 |
| 8 | Clear Level 4: The Cloud Uplink (Week 4) | Locked final escape route 4/4 and unlocked completion flag |

## Tools Used

- TryHackMe Advent of Cyber 2026 Day 24 web game ("The Final Showdown")
- Web browser

## SOC Analyst Perspective (Key Takeaways)

This capstone review challenges analysts to rapidly recall and apply concepts across the entire security lifecycle:

- **Phishing & OSINT:** Spotting lookalike domains, inspecting metadata, and understanding `robots.txt`.
- **Web Security:** Recognizing IDOR, Base64 obfuscation, SQLi, race conditions, and enforcing server-side authorization and prepared statements.
- **SOC & Forensics:** Using LOLBAS/LotL awareness, host/network/cloud log triage, magic-byte file identification, SSH auth log analysis, and proper alert escalation.
- **Cloud & AI Security:** Applying least privilege (vertical escalation), Lambda/S3 fundamentals, port knocking, and defending LLM agents against indirect prompt injection by separating data from instructions.
