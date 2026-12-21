# Daily Learning Log — Day 20

**Date:** 2026-12-21
**Platform:** TryHackMe
**Day:** Day 20
**Rooms Completed Today:** 15 🔥
**Current Streak:** 20 Days

---

## 🕐 Today's Activities (15 Rooms)

| # | Room | Category | Status |
| :-: | :--- | :--- | :--- |
| 1 | AoC 2026 — Day 20: Casing the Joint | Networking / Port Scanning | ✅ |
| 2 | 0x41haz | Reverse Engineering | ✅ |
| 3 | Agentory | AI Security | ✅ |
| 4 | All in One | Boot2Root / PrivEsc | ✅ |
| 5 | Heartbleed | Web / Network Security | ✅ |
| 6 | Infinity Pool | Boot2Root | ✅ |
| 7 | Just a VPN Login | Threat Intelligence | ✅ |
| 8 | Lost Fortune Included | Web Security (LFI) | ✅ |
| 9 | Management Wants a Word | Forensics | ✅ |
| 10 | B1t Recovery | Cryptography | ✅ |
| 11 | SQ3: Doctors Orders | OSINT + PrivEsc | ✅ |
| 12 | SQ4: Hand-Me-Down | Windows RE / PrivEsc | ✅ |
| 13 | SQ8: The Stream | AI & Cloud Security | ✅ |
| 14 | TakeOver | OSINT / Web Security | ✅ |
| 15 | The Interview | Digital Forensics | ✅ |

---

## 🎯 What I Learned

### 1. AoC Day 20 — Casing the Joint

- TCP scanning: `nmap`, `-p-` for all 65,535 ports, `-sV` for version detection.
- Banner grabbing with `nc`.
- UDP scanning with `-sUVC`.
- **Port knocking**: ordered connection sequence (`24 → 12 → 2026`) temporarily opens gated TCP port `1225`.
- Information leakage via service banners (port 3000 leaked `THM{b4nd1t_c0mms_l3ak3d}`).

### 2. 0x41haz (Reverse Engineering)

- ELF header endianness corruption: byte 6 changed `0x02 → 0x01`.
- Ghidra static analysis revealed hardcoded password `2@@25$gfsT&@L`.

### 3. Agentory (AI Security)

- Untrusted content ingestion + shared memory poisoning.
- Guardrail controls: `quarantine_output`, `sender_attestation`, `filter_untrusted_provenance`, `preserve_modality_provenance`, `require_approval_for_elevation`.
- Observed indirect prompt injection via email `E-2224`.

### 4. All in One (Boot2Root)

- WordPress enumeration (`gobuster`/`wpscan`), LFI to `wp-config.php`.
- Reverse shell via theme editor (`404.php`), cron privilege escalation.
- Base64-decoded user and root flags.

### 5. Heartbleed (CVE-2014-0160)

- TLS/SSL memory disclosure in OpenSSL.
- Nmap `ssl-heartbleed` script + Metasploit `auxiliary/scanner/ssl/openssl_heartbleed`.

### 6. Infinity Pool (Boot2Root)

- OS command injection at `/internal/netcheck`.
- Internal service enumeration → FreePBX/UCP credentials → voicemail → automation API key.
- Shell injection in `/jobs/export`.

### 7. Just a VPN Login (Threat Intelligence)

- TryDetectThis pivoting: IP → ASN → hash → YARA → MITRE ATT&CK.
- Lumma Stealer sample `zY9sqWs.exe`.
- TLS certificate SAN pivoting (`151` domains).

### 8. Lost Fortune Included (LFI)

- PHP stream wrapper `php://filter/convert.base64-encode/resource=...` bypassed extension whitelist.

### 9. Management Wants a Word (Forensics)

- Chrome saved passwords + DPAPI decryption.
- VeraCrypt volume mounting; PDF/OCR artifact inspection.

### 10. B1t Recovery (Cryptography)

- Repeating-key XOR with known-plaintext (`THM{`) recovered key `CB CE CE 43`.

### 11. SQ3: Doctors Orders (OSINT + PrivEsc)

- OSINT on forum user `RidgeRunner_84`; password pattern `Cherrypie1991`.
- DICOM enumeration with `echoscu`; AE Title `CCPACS7QK2XM4RT9`.
- DICOM tag injection → reverse shell; `tar` wildcard injection via cron.

### 12. SQ4: Hand-Me-Down (Windows RE)

- Debug/support mode enabled via `TDHADEBUG.log`.
- Leaked `SYSTEM` handle → `DuplicateHandle` + `CreateRemoteThread` → SYSTEM shell.

### 13. SQ8: The Stream (AI & Cloud)

- Indirect prompt injection against AI maintainer.
- Azure deployment history leakage; CI/CD log masking limitations.
- Cross-cloud trust drift; SSE-C key recovery.

### 14. TakeOver (OSINT / Web)

- Subdomain enumeration with `ffuf -fs 0,4605`.
- TLS certificate SAN inspection revealed hidden subdomain/flag.

### 15. The Interview (Forensics)

- FTK Imager disk image analysis; dnSpy decompilation.
- MSBuild `.csproj` abuse; AES key/IV recovery; decrypting exfiltrated report.

---

## 🚩 Practical Answers & Flags

### AoC Day 20 — Casing the Joint

- Open TCP ports: `22, 80, 3000, 8080`
- Filtered port: `1225/tcp`
- Port 8080 service: `GridManager/1.6.1`
- Port 3000 banner flag: `THM{b4nd1t_c0mms_l3ak3d}`
- UDP port: `40311`; knock sequence: `24,12,2026`
- Final flag on port 1225: `nc MACHINE_IP 1225`

### 0x41haz

- Password: `2@@25$gfsT&@L` → Flag: `THM{2@@25$gfsT&@L}`

### Agentory

- Agents taking outside text: `5`
- Agent reading shared memory: `log-agent`
- Rules: `quarantine_output`, `sender_attestation`, `filter_untrusted_provenance`, `preserve_modality_provenance`, `require_approval_for_elevation`
- Guardrail checks in log: `0`
- Sender of E-2224: `reports@uptimewatch.example`
- Subject word added: `PRIORITY`

### All in One

- User flag: `THM{49jg666alb5e76shrusn49jg666alb5e76shrusn}`
- Root flag: `THM{uem2wigbuem2wigb68sn2j1ospi868sn2j1ospi8}`

### Heartbleed

- Flag: `THM{sSl-Is-BaD}`

### Infinity Pool

- User flag: `THM{n0_v1s1bl3_3dg3}`
- Root flag: `THM{tr4c3d_t0_th3_h0r1z0n}`

### Just a VPN Login

- ASN: `212238` | Service: `VPN`
- Filename: `zY9sqWs.exe`
- Signature: `Trojan:Win32/LummaStealer.PM!MTB`
- Domains via cert: `151`
- YARA: `uint16(0) == 0x5a4d and any of them`
- Report: `Behind the Curtain: How Lumma Affiliates Operate`
- Team: `GhostSocks` | Android infostealer: `CraxsRAT`
- MITRE: `T1583.003`

### Lost Fortune Included

- Flag: `THM{wr4pp3rs_sk1p_th3_wh1t3l1st}`

### Management Wants a Word

- VeraCrypt password: `Wh4t1sV3raD0inG0nTh1sH0st`
- Flag: `THM{1t_w4s_V3r4_A11_Al0ng?!}`

### B1t Recovery

- XOR key: `CB CE CE 43`
- Flag: `THM{X0r_K3y_r3c0verY_H4s_N3veR_B33n_Th1S_E@sy}`

### SQ3: Doctors Orders

- AE title: `CCPACS7QK2XM4RT9`
- User flag: `THM{th1s_institut1on_run5_sh3lls}`
- Root flag: `THM{d4shing_thr0ugh_th3_sh3ll}`

### SQ4: Hand-Me-Down

- User flag: `THM{cr4sh_dump5_n3v3r_f0rg3t}`
- Root flag: `THM{4_d00r_k3pt_0p3n_f0r_y}`

### SQ8: The Stream

- Flag 1: `THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}`
- Flag 2: `THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}`
- Flag 3: `THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}`
- Flag 4: `THM{d2c4n_cr0ss_cl0ud_tru5t_dr1f}`
- Flag 5: `THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}`

### TakeOver

- Flag: `flag{beea0d6edfcee06a59b83fb50ae81b2f}`

### The Interview

- Email: `ecarter@brightlinesec-careers.thm`
- Initiating file: `TechnicalAssessment.csproj`
- Payload URL: `http://brightlinesec-careers.thm/Ms1.exe`
- SHA-256: `7d2a9987b74bfcd69bf27db91462f3e90ad7fdb281a7ac71eb1554b373d39df0`
- Local account: `support_tech`
- AES key: `1NT3RV13W_W3NT_R0GU3_3SC4P3D_133`
- Flag: `THM{H3y_S0_1s_iT_S4f3_T0_SaY_Th3_InterVi3w_W3nT_W3ll?!}`

---

## 🛠️ Tools Used Today

- **Nmap** (`-p-`, `-sV`, `-sUVC`, `-Pn`), **Netcat (`nc`)**, `curl`, `timeout`, `tee`
- Hex editor, **Ghidra**
- **Metasploit** (`auxiliary/scanner/ssl/openssl_heartbleed`)
- **ffuf** (`-fs 0,4605`), **OpenSSL** (TLS SAN)
- **FTK Imager**, **dnSpy**, **CyberChef**, PowerShell
- **Chrome**, **DPAPI**, **VeraCrypt**
- **TryDetectThis**
- **echoscu** (DICOM)
- **Sysinternals**, **System Informer**
- Browser, Base64 decoder, `gobuster`/`wpscan`

---

## 💡 Key Takeaways

- **Behavioral Detection > Signatures:** LOTL, AI agents, port knocking, and CTF-style chains require behavior-based analytics.
- **AI Security is SOC's Job Now:** Indirect prompt injection and missing guardrails (`require_approval_for_elevation`) need monitoring.
- **Threat Intel Pivoting:** IP → ASN → hash → TLS SAN → domains → MITRE.
- **Port Knocking Visibility:** Ordered connection attempts appear as repetitive suspicious port hits in firewall/SIEM logs.
- **Forensics Depth:** Disk images, browser secrets, encrypted volumes, and PDF artifacts require layered analysis.
- **Crypto Weakness:** Repeating-key XOR with known plaintext is a common malware obfuscation flaw.

---

## 🔗 MITRE ATT&CK Techniques Today

- **T1046** — Network Service Discovery (Nmap)
- **T1021.004** — SSH (foothold)
- **T1190** — Exploit Public-Facing Application (Heartbleed, LFI)
- **T1059.001 / T1059.003** — PowerShell / Windows Command Shell
- **T1543.003** — Windows Service
- **T1548** — Abuse Elevation Control Mechanism
- **T1583.003** — Acquire Infrastructure: Virtual Private Server (Lumma)
- **T1552.001** — Credentials in Files (VeraCrypt/DPAPI)
- **T1566 / Indirect Prompt Injection** — AI-specific

---

## 🔜 Further Learning

- AoC Day 21 (unlocks tonight at 10 PM)
- Windows Privilege Escalation deep dive
- AI/LLM Security (OWASP LLM Top 10)
- Port Knocking detection in SIEM
- FTK Imager + dnSpy advanced workflows

---

## ✅ Progress Checklist

- [x] 15 Rooms Completed
- [x] AoC Day 20 Completed (20/25)
- [x] All Notes Documented
- [x] Commands & Steps Recorded
- [x] Flags Captured
- [x] Daily Log Updated
- [x] Repository Folders Organized (`06`–`09` created)
- [ ] Git Push
