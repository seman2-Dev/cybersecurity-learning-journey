# Chrome

**Category:** Forensics
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Analyze Chrome forensic files and a malicious transfer binary to recover saved passwords and URLs.

## Key Concepts Learned

- Chrome AppData forensic analysis
- DPAPI master key recovery
- AES key/IV extraction from .NET binary
- SMB PCAP analysis
- Saved password decryption

## Practical Answers / Notes

- First password: `bubbles`
- First index URL (defanged): `hxxps[://]mysecuresite[.]thm/`
- First index password: `Sup3rPaS$w0rd1`
- Second index URL (defanged): `hxxps[://]worksite[.]thm/`
- Second index password: `Sup3rSecurR3!`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Extract `chromefiles.zip` and analyze PCAP/SMB traffic | Found `transfer.exe` and encrypted `files.zip` |
| 2 | Reverse `transfer.exe` with dnSpy/Ghidra | Recovered hardcoded AES key and IV |
| 3 | Decrypt `files.zip` | Obtained Chrome AppData |
| 4 | Use `bubbles` to crack DPAPI master key | Unlocked Chrome `Login Data` |
| 5 | Decrypt saved passwords | Recovered both index URLs/passwords |

## Tools Used

- Wireshark
- dnSpy/Ghidra
- DPAPI tools
- Chrome forensics

## SOC Analyst Perspective (Key Takeaways)

Shows how browser secrets and DPAPI are high-value forensic artifacts; SOC should monitor credential theft and suspicious archive transfers.
