# Phantom Fob

**Category:** Hardware / Automotive / CAN Bus  
**Date Completed:** 2026-12-20  
**Room Link:** <https://tryhackme.com/room/phantomfob>

## Room Overview

A TryHackMe room focused on a demo vehicle’s CAN bus. You are given a key fob that can Lock and sound the Horn but has no Unlock button, and you must analyze CAN messages and forge an Unlock message rather than replay a changing code.

## Key Concepts Learned

- CAN Bus as an internal vehicle network where components broadcast messages
- Key fob behavior: Lock and Horn available, no Unlock button
- Manufacturer claim that the unlock command “can’t be copied”
- Codes change every second
- Forging the signal instead of replaying it
- Reverse engineering how door commands are built
- Crafting an Unlock message manually

## Practical Answers / Notes

- **Flag:** `THM{C4r_H4cking_is_kind4_c00l}`
- Screenshot confirms: **Room completed: 100%**
- Screenshot confirms the flag was accepted as the **Correct Answer**
- AttackBox was connected in the screenshot
- Attacker machine IP shown in screenshot: `10.49.180.218`
- Lab machine status shown as Off in the screenshot at capture time
- No live CLI commands or command outputs were captured in this chat

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `[FILL FROM LAB]` | `[FILL FROM LAB]` |

**Note:** No commands were captured in the chat. Replace the placeholder with the actual CAN analysis / forging steps from your lab notes.

## Tools Used

Not captured in chat. `[FILL FROM LAB]`

## SOC Analyst Perspective (Key Takeaways)

This room is useful for SOC analysts because automotive and embedded systems increasingly appear in security monitoring. The core lesson — distinguishing replay attacks from signal forgery and understanding broadcast-based protocols like CAN — maps to real-world work in anomaly detection, protocol analysis, and investigating unauthorized command injection on embedded networks.
