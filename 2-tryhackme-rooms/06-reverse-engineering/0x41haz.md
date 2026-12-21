# 0x41haz

**Category:** Reverse Engineering
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A simple reversing challenge requiring ELF header repair and binary analysis to recover a password.

## Key Concepts Learned

- ELF header endianness corruption
- Hex editing to repair binaries
- Static analysis with Ghidra
- Hardcoded password comparison logic

## Practical Answers / Notes

- Password: `2@@25$gfsT&@L`
- TryHackMe submission format: `THM{2@@25$gfsT&@L}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Hex editor: change 6th byte `0x02` → `0x01` | Repaired ELF endianness |
| 2 | Ghidra disassembly | Found hardcoded string `2@@25$gfsT&@L` |
| 3 | Compare input length 13 and character-by-character match | Confirmed password |

## Tools Used

- Hex editor
- Ghidra

## SOC Analyst Perspective (Key Takeaways)

Useful for malware triage: corrupted headers and hardcoded strings are common in reverse engineering; analysts must recognize anti-reversing tricks.
