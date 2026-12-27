# Daily Learning Log — Day 22

**Date:** 2026-12-23
**Platform:** TryHackMe
**Day:** Day 22
**Rooms Completed Today:** 4
**Current Streak:** 22 Days 🔥

---

## 🕐 Today's Activities

| # | Room | Category | Status |
| :-: | :--- | :--- | :--- |
| 1 | CherryBlossom | Boot2Root / Crypto | ✅ |
| 2 | Do Not Disturb | Boot2Root / Web | ✅ |
| 3 | Fool's Mate, Revenge | Web Security | ✅ |
| 4 | The Hollow Shell | Web Security | ✅ |

---

## 🎯 What I Learned

### 1. CherryBlossom (Boot2Root / Crypto)

- **Anonymous SMB share enumeration** → downloaded `journal.txt` (Base64-encoded PNG).
- **stegpy** extraction → `_journal.zip`; **hexedit** to fix ZIP header.
- ZIP crack (John/fcrackzip) → `Journal.ctz` (CherryTree) → Journal Flag + `lily` creds.
- SSH as `lily` → `/var/backups/shadow.bak` → crack `johan` hash.
- `su - johan` → User Flag.
- **CVE-2019-18634** (`sudo pwfeedback` stack buffer overflow) → root.
- **Flags:**
  - Journal: `THM{054a8f1db7618f8f6a41a0b3349baa11}`
  - User: `THM{cb064113d54e24dc84f26b1f63bf3098}`
  - Root: `THM{d4b5e228a567288d12e301f2f0bf5be0}`

### 2. Do Not Disturb (Boot2Root / Web — Hacker Holidays 2026 Day 7)

- **MongoDB NoSQL injection**: `password[$ne]=null` with `attendant` → bypassed login → `/staff`.
- **EJS SSTI**: `<%= process.mainModule.require('fs').readFileSync('/home/poolside/user.txt','utf8') %>` → RCE as `poolside`.
- **Node.js inspector** at `127.0.0.1:9229` (via `lotus-telemetry.service`) → `pipelinesvc` context.
- **`debugfs -R "cat /root/root.txt" /dev/nvme0n1p1`** (using `disk` group) → Root Flag.
- **Flags:**
  - User: `THM{w4rm_s3ss10n_h1j4ck3d}`
  - Root: `THM{r4w_d1sk_4cc3ss_w4s_t00_much}`

### 3. Fool's Mate, Revenge (Web Security)

- **JavaScript Prototype Pollution** via `constructor.prototype` (bypassing `__proto__` filter).
- `POST /api/settings` with `{"constructor":{"prototype":{"unlocked":true}}}`.
- `POST /api/reset` → `POST /api/move {"from":"a1","to":"a8"}` → checkmate → flag.
- **Flag:** `THM{pr0t0_p0lluted_th3_r3f3r33}`

### 4. The Hollow Shell (Web Security — Hacker Holidays 2026 Day 10)

- **Info disclosure** in `/login` HTML comments → `concierge:StayNoticed2024!`.
- **Zip Slip**: malicious ZIP with `../` path traversal wrote Python file into `hooks/`.
- Netcat listener + trigger worker → reverse shell as `roomservice`.
- `cat /home/roomservice/flag.txt` → flag.
- **Flag:** `THM{z1p_sl1pp3d_1nt0_a_sh3ll}`

---

## 🛠️ Tools Used

- SMB client, stegpy, hexedit, John/fcrackzip, CherryTree, SSH
- NoSQL injection client, EJS SSTI, Node debugger, debugfs
- Burp Suite / HTTP client, ZIP manipulation, Netcat, Python

---

## 💡 Key Takeaways

- **Exposed shares + stego + weak backups** = credential chain.
- **NoSQLi / SSTI** = direct RCE path; debugger ports are goldmines.
- **Prototype Pollution** can bypass `__proto__` filters server-side.
- **Zip Slip** = dangerous archive extraction without path validation.
- **`disk` group** = raw block device access → filesystem permission bypass.
- **Old sudo CVE** (`pwfeedback`) = trivial root.

---

## ✅ Progress Checklist

- [x] 4 rooms completed & documented
- [x] All flags captured
- [x] Commands & Steps tables added
- [x] Daily log updated
- [ ] Git push
