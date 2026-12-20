# Flip

**Category:** Web Security / Cryptography
**Date Completed:** 2026-12-20
**Room Link:** <https://tryhackme.com/room/flip>

## Room Overview

The Flip room involves exploiting an AES-CBC bit-flipping vulnerability to bypass an admin login and capture the flag. The challenge provides source code and exposes a TCP service on port 1337.

## Key Concepts Learned

- AES-CBC bit-flipping / ciphertext malleability
- Manipulating encrypted blocks to alter plaintext
- Bypassing an admin login by changing a username from `bdmin` to `admin`
- Reviewing source code to understand authentication logic
- Interacting with a TCP service on port 1337
- Using a leaked ciphertext and modifying the first block to bypass login restrictions

## Practical Answers / Notes

- **Task 1 — Source Code:** Download the source code and review it before Task 2.
- **Task 2 — What is the flag?:** `THM{FliP_DaT_B1t_oR_G3t_Fl1pP3d}`
- **Lab title:** `Flip v2--badr`
- **Target IP:** `10.49.143.64`
- **Attacker IP:** `10.49.180.218`
- **Service:** TCP port `1337`
- **Admin credentials from source code:** `admin` / `sUp3rPaSs1`
- Direct admin login was blocked; the solution used username `bdmin` to obtain a leaked ciphertext, then flipped the appropriate bit in the first block to change the username back to `admin`, and submitted the modified ciphertext to log in and capture the flag.

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Download Task Files / source code | Review the source code before Task 2 |
| 2 | Connect to the server on TCP port `1337` using Netcat or another TCP client | Interact with the challenge service. Exact command not captured in chat: `[FILL FROM LAB]` |
| 3 | Use username `bdmin` | Obtain the leaked ciphertext |
| 4 | Flip the appropriate bit in the first ciphertext block | Change the encrypted username from `bdmin` to `admin` |
| 5 | Submit the modified ciphertext / log in as `admin` | Capture the flag: `THM{FliP_DaT_B1t_oR_G3t_Fl1pP3d}` |

## Tools Used

- Netcat / TCP client
- Source code review

## SOC Analyst Perspective (Key Takeaways)

This room demonstrates why encryption without integrity protection is dangerous. AES-CBC is malleable, and an attacker who can modify ciphertext can potentially alter plaintext without knowing the key. For a SOC Analyst, this reinforces the importance of monitoring authentication anomalies, understanding cryptographic failure modes, and recognizing that encrypted traffic is not automatically trustworthy. It also highlights the value of reviewing application source code and logs when investigating login bypass attempts.
