# Crypto Failures

**Category:** Cryptography / Web
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Exploit a custom PHP encryption scheme using `crypt()` with a short salt and 8-byte blocks, then recover the encryption key.

## Key Concepts Learned

- Rolling your own crypto
- ECB-style cut-and-paste authentication bypass
- Byte-at-a-time key recovery
- `crypt()` 2-character salt weakness

## Practical Answers / Notes

- Web flag: `THM{ok_you_f0und_w3b_fl4g_6cbe2bc}`
- Encryption key: `THM{Traditional_Own_Crypto_is_Always_Surprising!_and_this_hope fully_is_not_easy_to_crack_e41d20b5b0989cac65ed4a090cace944bf30e6d3ab88f9d447f52fd2140525b9}`  
  (chat-এ যেভাবে appeared; lab থেকে exact copy verify করুন)

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Review `index.php.bak` | Found custom `crypt()` encryption logic |
| 2 | Cut-and-paste first 8-byte block for `admin:` | Bypassed authentication and got web flag |
| 3 | Byte-at-a-time brute force via `User-Agent` length manipulation | Recovered `ENC_SECRET_KEY` |

## Tools Used

- Browser
- PHP source review
- Custom scripts

## SOC Analyst Perspective (Key Takeaways)

Demonstrates why custom crypto and weak salts are dangerous; SOC analysts should flag custom encryption and repeated authentication anomalies.
