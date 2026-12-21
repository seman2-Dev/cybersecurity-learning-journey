# B1t Recovery

**Category:** Crypto
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A crypto challenge involving repeating-key XOR and known-plaintext key recovery.

## Key Concepts Learned

- Repeating-key XOR
- Known-plaintext attack
- Short key recovery
- Base64/hex flag decoding

## Practical Answers / Notes

- Flag: `THM{X0r_K3y_r3c0verY_H4s_N3veR_B33n_Th1S_E@sy}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | XOR ciphertext first 4 bytes `9F 86 83 38` with `THM{` (`54 48 4D 7B`) | Recovered key `CB CE CE 43` |
| 2 | XOR decrypt with repeating key | Recovered flag |

## Tools Used

- Python/CyberChef-style XOR analysis

## SOC Analyst Perspective (Key Takeaways)

Useful for malware config and encrypted string analysis; recognizing weak XOR keys helps analysts decode obfuscated payloads.
