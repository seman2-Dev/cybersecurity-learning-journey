# Defensive Security Intro

**Category:** SOC / Blue Team / Defensive Security
**Date Completed:** 2026-12-10
**Room Link:** <https://tryhackme.com/room/defensivesecurityintro2>

## Room Overview

This room introduces the responsibilities of a Security Operations Center (SOC) through a simulated incident at FakeBank, covering alert triage, account containment, and updating threat intelligence.

## Key Concepts Learned

- **SOC Responsibilities:** Monitoring alerts, triaging suspicious events, and coordinating incident response.
- **Incident Response Priorities:** When a breach is detected, the first priority is not reckless immediate eradication, but proper containment and evidence preservation to understand scope and persistence.
- **Threat Intelligence (TI):** Documenting adversary tactics, targeted accounts, targeted endpoints, and attack types (e.g., brute-force) to keep defensive systems updated.
- **Account Containment:** Disabling/locking compromised or targeted user accounts to stop ongoing brute-force or unauthorized access attempts.

## Practical Answers / Notes

- First priority on breach is immediate elimination? `False` (contain and preserve evidence first)
- Protecting FakeBank: Lock account `dave.saunders` via padlock icon -> Flag: `THM{THREAT-BLOCKED}`
- Updating Threat Intelligence for `ShadowFigures`:
  - Targeted Username: `dave.saunders`
  - Targeted Page: `/login`
  - Type of Attack: `BruteForcing`
  - Success Flag: `THM{FAKEBANK-SECURED}`

## Tools Used

- SOC Event Management Dashboard
- Account Management Console
- Threat Intelligence Platform

## SOC Analyst Perspective (Key Takeaways)

A SOC analyst's daily workflow revolves around alert triage, containment, and intelligence sharing. Locking accounts and updating threat intelligence ensure adversaries cannot pivot or repeat successful attack patterns against other parts of the organization.
