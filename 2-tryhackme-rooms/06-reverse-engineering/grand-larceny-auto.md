# Grand Larceny Auto

**Category:** Reverse Engineering
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Reverse-engineer a small 3D crime game to break into a vault the developers made unreachable.

## Key Concepts Learned

- Godot/.NET game reverse engineering
- Vault unlock logic analysis
- WantedStars check and key derivation mismatch
- Patching game logic

## Practical Answers / Notes

- Flag: `THM{h0tf1x3d_my_0wn_w4nt3d_l3v3l}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Analyze `TryOpen()` logic | Found `WantedStars >= 6` check |
| 2 | Analyze key derivation `CryptoUtil.DeriveKey("stars=" + player.WantedStars)` | Key requires exactly 6 stars |
| 3 | Patch/force `WantedStars = 6` | Decrypted vault and recovered flag |

## Tools Used

- dnSpy / .NET decompiler
- Godot/.NET analysis

## SOC Analyst Perspective (Key Takeaways)

Shows how logic bugs and client-side trust can be abused; useful for understanding game/malware reverse engineering basics.
