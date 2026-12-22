## ➕ Additional 16 Rooms Completed (2026-12-22)

### Web Security (2)

- Capture Returns — OCR CAPTCHA bypass, `elias:bentley` → `THM{7af71c3b1658eb524cc856d9c9aaf852}`
- Carpe Diem 1 — GraphQL + KeePass → `THM{So_Far_So_Good_So_What}`, `THM{You_Found_TheFLag_Well_Done!}`

### Cryptography (1)

- Crypto Failures — PHP `crypt()`, cut-and-paste, byte-at-a-time key recovery → Web flag: `THM{ok_you_f0und_w3b_fl4g_6cbe2bc}`

### Forensics (2)

- Packed Light — PCAP Cookie exfil, Base64 + XOR key `H` → `THM{V3r4_1s_w4tch1ng_0veR_y0u}`
- Chrome — DPAPI master key `bubbles`, AES key extraction → URLs/passwords recovered

### Reverse Engineering (2)

- Grand Larceny Auto — Godot `.NET` wanted-stars check → `THM{h0tf1x3d_my_0wn_w4nt3d_l3v3l}`
- Grand Larceny Auto II — `/session → /checkpoint → /claim` role forgery → `THM{Th4ts_th3_wr0ng_g4m3_t0mmy}`

### Boot2Root (8)

- Rabbit Hole — `THM{this_is_the_way_step_inside_jNu8uJ9tvKfH1n48}`
- Sea Surfer — SSRF→LFI→RCE→SSH hijack → user/root flags
- Year of the Fox — Command injection + PATH hijack
- Year of the Owl — SNMP `openview` → WinRM → SAM/SYSTEM → PtH
- Adventure Time — Vigenère/spoon/stego/Exim CVE-2019-10149 (5 flags)
- Fusion Corp — AD AS-REP + LDAP + `SeBackupPrivilege` (3 flags)
- Hamlet — WebAnno/FTP/John → 6 flags
- Misguided Ghosts — Docker escape + tmux hijack → user/root flags

### AI Security (1)

- AoC Day 22: Booby-Trapped Invite — indirect prompt injection → `THM{1nd1r3ct_1nj3ct10n_pwn3d}`

**Total rooms today:** 17 (1 AoC Day 21 + 1 AoC Day 22 + 15 standard)
