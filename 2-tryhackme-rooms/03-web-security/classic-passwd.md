# Classic Passwd

**Category:** Reverse Engineering / Binary Authentication Bypass
**Date Completed:** 2026-12-20
**Room Link:** <https://tryhackme.com/room/classicpasswd>

## Room Overview

Practice reverse engineering skills by analyzing a login program and bypassing its password check to retrieve the flag.

## Key Concepts Learned

- Basic reverse engineering of a compiled login program
- Using dynamic analysis to observe authentication logic
- Intercepting library calls such as `strcmp`
- Identifying the correct username/password comparison path
- Bypassing a simple login check to retrieve the flag

## Practical Answers / Notes

- The program’s login check was analyzed using `ltrace`.
- The `strcmp` call revealed the correct username: `AGB6js5d9dkG7`.
- Entering the correct username allowed access to the program and printed the flag.
- Flag: `THM{65235128496}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | [FILL FROM LAB] | Used `ltrace` to intercept the `strcmp` call and reveal the correct username: `AGB6js5d9dkG7` |
| 2 | [FILL FROM LAB] | Entered the recovered username into the program to retrieve the flag: `THM{65235128496}` |

## Tools Used

- `ltrace`

## SOC Analyst Perspective (Key Takeaways)

This room reinforces how authentication logic can be analyzed at the binary level. For a SOC Analyst, understanding dynamic analysis and function-call interception is useful when investigating suspicious binaries, malware samples, or unauthorized authentication bypass attempts. It also builds foundational skills for recognizing weak credential checks and interpreting reverse-engineering evidence during incident response.
