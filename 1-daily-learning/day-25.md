# Daily Learning Log — Day 26

**Date:** 2026-12-27
**Platform:** TryHackMe (Hacker Holidays 2026 + Others)
**Day:** Day 26
**Rooms Completed Today:** 5
**Current Streak:** 26 Days 🔥

---

## 🕐 Today's Activities

| # | Room | Category | Event |
| :-: | :--- | :--- | :--- |
| 1 | Beach Bar | Boot2Root / Web | Hacker Holidays 2026 – Day 5 |
| 2 | Borderlands | Network Pivoting / Boot2Root | Multi-host |
| 3 | Cache Me Outside | OSINT | Investigator |
| 4 | CryptoCabana | Cloud Security (Azure) | Hacker Holidays 2026 – Day 9 |
| 5 | Towel on the Sunbed | Web Exploitation / Business Logic | Hacker Holidays 2026 – Day 8 |

---

## 🎯 What I Learned

### 1. Beach Bar (Boot2Root / Web)

- `/login` HTML comments → `dj:dj` credentials.
- **Unsafe YAML deserialization** (PyYAML `!!python/object/apply`) → reverse shell as `bartender`.
- `ps aux` → `jukeboxd` running as root with plaintext password `SunsetSpritz2024!` in args → `su root`.
- **Flags:** `THM{y4ml_pl4yl1st_pwns_th3_b34ch}`, `THM{cr3d3nt14l_r3us3_4t_th3_b34ch_b4r}`

### 2. Borderlands (Multi-Host Network Pivoting)

- APK reverse (`apktool`) → `AND*` API key.
- `.git` dump (`GitHack`) + commit diff → `WEB*`, `GIT*` API keys.
- SQLi → shell → `/var/www` webapp flag.
- Pivot to `router1` → `/root/` flag.
- **BGP hijacking / route injection** → intercepted `flag_server ↔ flag_client` UDP & TCP.
- **Flags:** 4 (`Webapp`, `Router1`, `UDP`, `TCP`).

### 3. Cache Me Outside (OSINT)

- Leaked screenshot → Komoot profile → `github.com/jiml33t`.
- Git commit metadata / `.patch` → email `jimleepro1@gmail.com`.
- Email auto-reply → phone `+40 743 321 239`.
- Threads billboard `IRIGAȚII.RO` → Timișoara → tram stop `Piața Gheorghe Domășneanu`.
- **Answer:** `Jim Lee` / `Timișoara` / `Piața Gheorghe Domășneanu`.

### 4. CryptoCabana (Azure Cloud)

- `app.js` exposed **SAS token** (`sp=rl`).
- Enumerated containers → hidden `vault` → `backup-service-account.json` (Service Principal).
- Azure CLI login → Key Vault `ccabana-kv-f5scjagc`.
- **Secret version history** (`key-shard-2` previous version) → reconstructed 3 shards.
- **Flag:** `THM{n0t_ur_k3ys_n0t_ur_c01ns!}`

### 5. Towel on the Sunbed (Business Logic)

- Daily 24-hour reward claim — **race condition**.
- Burp Suite concurrent requests → 3 claims of 50 PONZI = 150 → Whale Vault.
- **Flag:** `THM{t0w3l_0n_th3_sunb3d_d0ubl3_sp3nt}`

---

## 🛠️ Tools Used

- Web browser, Burp Suite (Turbo Intruder)
- `apktool`, `GitHack`, SQLMap/manual SQLi
- Python / Nmap (custom port scan)
- BGP / routing tools
- `ps`, `su`, `cat`
- Netcat
- Azure CLI (`az`), Azure Cloud Shell, Azure Portal
- OSINT: Komoot, GitHub, Threads, Google Maps, email client

---

## 💡 Key Takeaways

- **Unsafe deserialization** (YAML/PyYAML) is remote code execution gold.
- **Process args leak credentials** — `ps aux` should be standard IR step.
- **Cloud identity:** SAS tokens and SP credentials in JS are top breaches.
- **Secret version history** in Key Vault/Vault is a common forensic artifact.
- **Race conditions:** burst duplicate API calls = business logic bypass.
- **OSINT pivoting:** commit metadata, auto-replies, billboard photos — small leaks → full identity.
- **BGP hijacking** extends network pentest to routing layer — rare and impressive.

---

## 🔗 MITRE ATT&CK Mapping

- **T1059** — Command & Scripting (YAML deserialization)
- **T1552.001** — Credentials in Files
- **T1078.004** — Cloud Accounts (Azure SP)
- **T1496** — Resource Hijacking / BGP manipulation concept
- **T1591** — Gather Victim Org Information (OSINT)

---

## ✅ Progress Checklist

- [x] 5 rooms completed & documented
- [x] All flags captured
- [x] Commands & Steps tables added
- [x] Daily log updated
- [ ] Git push
