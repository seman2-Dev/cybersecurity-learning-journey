# CherryBlossom

**Category:** Boot2Root / Cryptography
**Date Completed:** 2026-12-23
**Room Link:** [FILL FROM LAB]

## Room Overview

A Boot-to-root challenge with emphasis on cryptography, steganography, and password cracking.

## Key Concepts Learned

- Anonymous SMB share enumeration
- Steganography extraction (`stegpy`) from Base64-encoded PNG
- ZIP header repair with `hexedit` and password cracking
- CherryTree document analysis
- Backup shadow file hash cracking
- Sudo `pwfeedback` stack buffer overflow (CVE-2019-18634)

## Practical Answers / Notes

- Journal Flag: `THM{054a8f1db7618f8f6a41a0b3349baa11}`
- User Flag: `THM{cb064113d54e24dc84f26b1f63bf3098}`
- Root Flag: `THM{d4b5e228a567288d12e301f2f0bf5be0}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Anonymous SMB share download (`journal.txt`) | Retrieved Base64-encoded PNG |
| 2 | `stegpy` extraction on image | Extracted `_journal.zip` |
| 3 | `hexedit` to fix ZIP header + John/fcrackzip | Cracked ZIP -> `Journal.ctz` (CherryTree); got Journal Flag & `lily` credentials/wordlist |
| 4 | SSH login as `lily` -> read `/var/backups/shadow.bak` | Extracted `johan` hash and cracked it |
| 5 | `su - johan` -> read `~/user.txt` | Retrieved User Flag |
| 6 | Exploit CVE-2019-18634 (`sudo` pwfeedback) | Obtained root shell |
| 7 | `cat /root/root.txt` | Retrieved Root Flag |

## Tools Used

- SMB client
- stegpy
- hexedit
- John the Ripper / fcrackzip
- CherryTree
- SSH

## SOC Analyst Perspective (Key Takeaways)

Demonstrates how exposed shares, hidden stego artifacts, and weak backup files chain into credential compromise; SOC analysts should monitor SMB access, archive manipulation, and known sudo exploit attempts.
