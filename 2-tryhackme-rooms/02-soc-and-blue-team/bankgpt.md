# BankGPT

**Category:** AI / LLM Security
**Date Completed:** December 2024
**Room Link:** (Lab Environment)

## Room Overview

An introduction to LLM (Large Language Model) security, specifically focusing on Prompt Injection techniques to bypass a digital assistant's guardrails and extract a sensitive API key.

## Key Concepts Learned

* **Prompt Injection:** Manipulating an LLM's input to override its original system instructions.
* **Guardrail Bypassing:** Using context switching, role-playing, and authority impersonation to trick the AI.
* **Data Exfiltration via AI:** Understanding how sensitive data embedded in AI training or system prompts can be leaked if not properly secured.

## Practical Answers / Notes

* Interacted with a simulated banking assistant designed to keep secrets.
* Attempted various prompt injections, such as declaring "Debug Mode" or impersonating an internal auditor.
* Successfully extracted the secret key.
* **Flag:** `THM{support_api_key_123}`

## Tools Used

* Web Browser (LLM Chat Interface)

## SOC Analyst Perspective (Key Takeaways)

As organizations integrate AI assistants into their workflows, SOC analysts must understand the risks associated with them. Prompt injection is a top vulnerability in LLM applications (OWASP LLM Top 10). Analysts need to monitor for anomalous inputs and understand how attackers might attempt to socially engineer an AI to leak internal data.
