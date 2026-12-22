# Adventure Time

**Category:** Boot2Root / CTF
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

A fun CTF involving SSH, steganography, custom language decoding, port knocking-like service, and Exim privilege escalation.

## Key Concepts Learned

- SSH user enumeration
- Vigenère cipher
- Custom "spoon" language decoding
- Steganography
- Exim CVE-2019-10149 privilege escalation

## Practical Answers / Notes

- Flag1: `tryhackme{Th1s1sJustTh3St4rt}`
- Flag2: `tryhackme{N1c30n3Sp0rt}`
- Flag3: `tryhackme{N0Bl4ckM4g1cH3r3}`
- Flag4: `tryhackme{P1ngu1nsRul3!}`
- Flag5: `tryhackme{Th1s1s4c0d3F0rBM0}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | SSH as `apple-guards`; `cat /home/apple-guards/flag1` | Read Flag1 |
| 2 | `find / -user marceline -type f 2>/dev/null` | Found `helper` binary and Vigenère clue |
| 3 | Decode Vigenère to get `marceline` password `Abadeer` | Read Flag2 |
| 4 | Decode "spoon" language to `ApplePie`; send to port `31337` | Got `peppermint-butler` password `That Black Magic`; read Flag3 |
| 5 | Stego on `butler-1.jpg` with password `ToKeepASecretSafe` | Extracted `secret.zip`; brute-forced `gunter` password; read Flag4 |
| 6 | Exim CVE-2019-10149 privilege escalation | Root access; read Flag5 |

## Tools Used

- SSH
- Steghide
- Hashcat/John
- Exim exploit

## SOC Analyst Perspective (Key Takeaways)

Shows how custom encoding, stego, and old service CVEs chain to root; SOC should monitor unusual port usage, stego artifacts, and Exim exploitation attempts.
