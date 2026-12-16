# Daily Learning Log — Day 15

**Date:** 2026-12-15
**Platform:** TryHackMe
**Day:** Day 15
**Current Streak:** 15 Days 🔥

---

## 🕐 Today's Activities

| Room | Category | Status |
| :--- | :--- | :--- |
| AoC 2026 — Day 15: Who Turned Out the Lights? | Network Traffic Analysis / SOC / IR | ✅ Completed |

---

## 🎯 What I Learned

1. **Network Traffic Fundamentals:**
   - Data travels in `Packets` (envelopes) with source/destination `IP addresses`.
   - Network captures are stored as `PCAP` files.

2. **Wireshark Basics:**
   - Three panes: Packet List, Packet Details, Packet Bytes.
   - Display filters: `http`, `http.request.uri == "/login"`.
   - Identifying columns: `Destination`, `Source`, `Protocol`, `Info`.

3. **HTTP Stream Reconstruction:**
   - **Follow → HTTP Stream** reassembles packets into readable web conversations.
   - Helped recover page titles and login responses.

4. **Header & Credential Analysis:**
   - `User-Agent` anomalies revealed attacker client: `GET-Bandits/1.0`.
   - `Authorization` header contained Base64 credentials (auto-decoded by Wireshark).
   - Distinguished failed login (`401 Unauthorized`) from successful login.

5. **Incident Investigation:**
   - Traced requests to `/admin/blackout` — the page that cut Wareville's power.
   - Extracted flag from `/checkin?id=6` stream.

---

## 🧪 Practical Answers (Summary)

### Task 2: What Is Network Traffic

- Single "envelope" of data → **`Packet`**
- "From" and "To" information → **`IP address`**
- Saved recording (4-letter term) → **`PCAP`**

### Task 3: Wireshark Training (`training.pcapng`)

- Display filter for web traffic → **`http`**
- Column showing destination computer → **`Destination`**
- Single word in page `<title>` → **`welcome`**
- Accepted login credentials extracted from Packet 28 (`GET /login` → `Authorization` → `Credentials`)

### Task 4: Catching the GET Bandits (`blackout.pcapng`)

- Attacker User-Agent → **`GET-Bandits/1.0`**
- Page requested to cut power → **`/admin/blackout`**
- Admin login credentials → **`gridops:black0ut`**
- Flag → **`THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`**

---

## 🛠️ Tools Used

- **Wireshark** (Display Filters, Packet Details, Follow HTTP Stream, Packet Bytes)
- TryHackMe Lab Environment (Linux Desktop)

---

## 💡 Key Takeaways

- **PCAP = CCTV of the Network:** Captures are essential for incident response and forensics.
- **Filtering is Triage:** Real captures have massive noise—display filters isolate the signal.
- **Anomalous User-Agents = High-Fidelity Detection:** Custom strings like `GET-Bandits/1.0` are easy SIEM detection rules.
- **Base64 is NOT Encryption:** HTTP Basic Auth uses Base64—trivially reversible. Cleartext HTTP exposes credentials in transit.
- **HTTP Stream following** is a core Wireshark skill for reconstructing attacker actions.

---

## 🔗 SOC Analyst Perspective

- **Detection Ideas:**
  - Alert on unusual `User-Agent` strings (e.g., non-browser strings hitting admin endpoints).
  - Alert on HTTP `POST`/`GET` to sensitive paths like `/admin/*`, `/login`.
  - Monitor for `401` → `200` sequences on `/login` (credential brute force success).
- **Incident Response Workflow:** PCAP → isolate HTTP → follow stream → extract creds/IOCs → identify timeline → contain.
- **Cleartext Protocols:** HTTP admin panels are a goldmine for attackers; recommend HTTPS migration.

---

## 📚 Files Created / Updated

- `2-tryhackme-rooms/04-advent-of-cyber-2026/AoC-Day15-who-turned-out-the-lights.md`
- `2-tryhackme-rooms/04-advent-of-cyber-2026/README.md` (index → 15/25)
- `progress.md` (Day 15 added)
- `README.md` (streak updated)
- `1-daily-learning/2026/December/day-15.md` (this file)

---

## ✅ Progress Checklist

- [x] AoC Day 15 Room Completed
- [x] Notes Documented
- [x] Wireshark Practical Answers Saved
- [x] Repository Updated
- [x] Git Push Done

---

## 🔜 Further Learning

- AoC Day 16 (unlocks tonight at 10 PM)
- Practice Wireshark display filters on more PCAPs (try Malware-Traffic-Analysis.net)
- Learn tshark (CLI version) for automated PCAP parsing
- MITRE ATT&CK mapping: T1040 (Network Sniffing), T1078 (Valid Accounts)

---

## 🌟 Skill Unlocked

**Network Traffic Analysis (Level 1)** 🛰️

- PCAP reading
- HTTP stream reconstruction
- Credential extraction from headers
- Attacker fingerprinting via User-Agent
