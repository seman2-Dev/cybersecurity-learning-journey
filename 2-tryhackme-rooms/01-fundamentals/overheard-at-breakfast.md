# Overheard at Breakfast

**Category:** OSINT
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/hh-overheardatbreakfast-6f01793c>

## Room Overview

An OSINT challenge where you must analyze a leaked conversation to pivot from a target's email address to a hidden social media account and uncover a secret flag.

## Key Concepts Learned

* **Gravatar Enumeration:** Understanding how Gravatar links public profiles to email addresses using cryptographic hashes.
* **Hashing Algorithms:** Utilizing MD5 and SHA-256 to hash email addresses (lowercased and trimmed).
* **Base64 Decoding:** Recognizing and decoding Base64 strings found in web application responses.

## Practical Answers / Notes

* Extracted the target's email (`lambobytelotushotel@gmail.com`) from the provided chat log.
* Identified the "free tool starting with G" as Gravatar.
* Hashed the email and queried the Gravatar API (`https://gravatar.com/<hash>.json`).
* Found a Base64 encoded string in the `aboutMe` field.
* **Flag:** `THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}`

## Tools Used

* Gravatar API
* CyberChef (for Hashing and Base64 decoding)

## SOC Analyst Perspective (Key Takeaways)

OSINT is a critical skill for Threat Intelligence and Incident Response. Understanding how to pivot from an email address to a public profile using hashing techniques is essential for tracking threat actors, identifying exposed credentials, or understanding the digital footprint of a target during an investigation.
