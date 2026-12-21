# The Interview

**Category:** Forensics
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A Windows disk image forensic investigation into a recruiter phishing and malware incident.

## Key Concepts Learned

- Forensic image analysis with FTK Imager
- MSBuild `.csproj` abuse
- dnSpy decompilation
- AES key/IV recovery from malware
- Decrypting exfiltrated report

## Practical Answers / Notes

- Email address: `ecarter@brightlinesec-careers.thm`
- File containing initiating command: `TechnicalAssessment.csproj`
- Payload URL: `http://brightlinesec-careers.thm/Ms1.exe`
- SHA-256: `7d2a9987b74bfcd69bf27db91462f3e90ad7fdb281a7ac71eb1554b373d39df0`
- Local account added: `support_tech`
- Encryption key: `1NT3RV13W_W3NT_R0GU3_3SC4P3D_133`
- Flag: `THM{H3y_S0_1s_iT_S4f3_T0_SaY_Th3_InterVi3w_W3nT_W3ll?!}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | dnSpy: open `Ms1.exe` → Go to Entry Point | Found AES key/IV |
| 2 | PowerShell AES-CBC decrypt `BrightlineSecPartners-InternalReport04.csv.enc` | Decrypted report |
| 3 | PowerShell hex decode `Access_Token` | Recovered flag |

## Tools Used

- FTK Imager
- dnSpy
- CyberChef
- PowerShell

## SOC Analyst Perspective (Key Takeaways)

Excellent phishing-to-malware forensic chain; SOC analysts should recognize MSBuild abuse, suspicious recruiter domains, and encrypted exfiltration artifacts.
