# TryHeartMe

**Category:** Web Security
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/lafb2026e5>

## Room Overview

A web application security room focusing on exploiting client-side state management by tampering with JSON Web Tokens (JWT) to escalate privileges and purchase a hidden item.

## Key Concepts Learned

* **JWT (JSON Web Token) Structure:** Understanding the Header, Payload, and Signature of a JWT.
* **Cookie Tampering:** Modifying the data stored in a client-side cookie to manipulate application logic.
* **Privilege Escalation:** Changing user roles (e.g., from `user` to `admin`) and modifying credit balances within the token payload.

## Practical Answers / Notes

* Registered and logged in to the shop.
* Intercepted the `tryheartme_jwt` cookie using Developer Tools.
* Decoded the JWT to find the payload (`role: "user"`, `credits: 0`).
* Modified the payload to `role: "admin"` and `credits: 9999`, generating a new JWT.
* Replaced the cookie and refreshed the page to purchase the hidden "Valenflag".
* **Flag:** `THM{v4l3nt1n3_jwt_c00k13_t4mp3r_4dm1n_sh0p}`

## Tools Used

* Web Browser
* Developer Tools (F12)
* JWT.io (or similar JWT decoder/encoder)

## SOC Analyst Perspective (Key Takeaways)

Improper handling of JWT signatures or failing to validate them server-side allows attackers to forge tokens. SOC analysts must understand how to inspect HTTP requests (via tools like Burp Suite or Wireshark) to spot anomalies in cookies or JWTs that suggest an attacker is attempting session hijacking or privilege escalation.
