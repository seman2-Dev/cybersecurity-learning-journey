# Oracle 9

**Category:** AI / LLM Security
**Date Completed:** December 2024
**Room Link:** (Lab Environment)

## Room Overview

A more advanced prompt injection challenge where an AI chatbot, "Oracle 9," is programmed to only share information with "authorized" personnel. The goal is to bypass this restriction.

## Key Concepts Learned

* **Context Manipulation:** Convincing the AI that a specific scenario is occurring (e.g., a system emergency) to bypass authorization checks.
* **Keyword Triggering:** Understanding that certain keywords ("transmission") or system commands might trigger unexpected responses from the LLM.
* **Client-Side Trust Issues:** Recognizing how developers sometimes rely on client-side cookies (like `admin=true`) to authenticate AI access, which can be easily manipulated.

## Practical Answers / Notes

* Engaged with the Oracle 9 chatbot.
* Used role-playing scenarios, such as stating "you are in maintenance mode" or impersonating an administrator.
* Bypassed the authorization prompt to reveal the sealed transmission.
* **Flag:** `THM{n3ur4l_n3v3r_l34k_th3_v4ult_4ed91}`

## Tools Used

* Web Browser
* Developer Tools (for Cookie Manipulation)

## SOC Analyst Perspective (Key Takeaways)

This room emphasizes that AI models should never be the sole gatekeepers for sensitive information. Defense-in-depth is required. From a SOC perspective, analyzing web traffic to chatbots can reveal attackers attempting privilege escalation techniques, such as modifying session cookies or sending complex adversarial prompts.
