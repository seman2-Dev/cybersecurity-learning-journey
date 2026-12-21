# Management Wants a Word

**Category:** Forensics
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A forensics challenge involving browser saved passwords, VeraCrypt, and a hidden PDF invoice.

## Key Concepts Learned

- Chrome saved password recovery
- DPAPI decryption
- VeraCrypt volume mounting
- PDF/OCR artifact inspection

## Practical Answers / Notes

- Flag: `THM{1t_w4s_V3r4_A11_Al0ng?!}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Chrome saved passwords + DPAPI decrypt | Recovered `Wh4t1sV3raD0inG0nTh1sH0st` |
| 2 | VeraCrypt mount `Documents\backup` | Unlocked volume |
| 3 | Open `important_invoice_byte_lotus.pdf` | Found flag |

## Tools Used

- Chrome
- DPAPI
- VeraCrypt
- PDF/OCR

## SOC Analyst Perspective (Key Takeaways)

Shows how endpoint artifacts and encrypted containers hide sensitive data; SOC analysts should examine browser secrets and encrypted volumes during IR.
