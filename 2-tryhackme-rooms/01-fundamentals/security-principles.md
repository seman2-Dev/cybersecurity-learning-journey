# Security Principles

**Category:** Security Fundamentals / SOC Foundations
**Date Completed:** 2026-12-20
**Room Link:** <https://tryhackme.com/room/securityprinciples>

## Room Overview

This room introduces foundational security principles, including the CIA triad, the DAD triad, security models, Defence-in-Depth, ISO/IEC 19249, Zero Trust versus Trust but Verify, and the relationship between vulnerability, threat, and risk.

## Key Concepts Learned

- **CIA Triad:** Confidentiality, Integrity, Availability.
- **DAD Triad:** Disclosure, Alteration, Destruction/Denial — the opposite of CIA.
- **Beyond CIA:** Authenticity and Nonrepudiation.
- **Parkerian Hexad:** Availability, Utility, Integrity, Authenticity, Confidentiality, Possession.
- **Bell-LaPadula Model:** Protects confidentiality; "no read up, no write down" — summarized as "write up, read down."
- **Biba Model:** Protects integrity; "no read down, no write up" — summarized as "read up, write down."
- **Clark-Wilson Model:** Protects integrity using CDIs, UDIs, TPs, and IVPs.
- **Defence-in-Depth:** Multiple layers of security controls; also called Multi-Level Security.
- **ISO/IEC 19249 Architectural Principles:** Domain Separation, Layering, Encapsulation, Redundancy, Virtualization.
- **ISO/IEC 19249 Design Principles:** Least Privilege, Attack Surface Minimisation, Centralized Parameter Validation, Centralized General Security Services, Preparing for Error and Exception Handling.
- **Trust but Verify:** Trust an entity but verify behavior through logging and monitoring.
- **Zero Trust:** "Never trust, always verify"; every entity is treated as adversarial until proven otherwise. Microsegmentation is a common implementation.
- **Vulnerability vs Threat vs Risk:** Vulnerability is a weakness; threat is a potential danger that could exploit it; risk is the likelihood of exploitation combined with business impact.
- **Shared Responsibility Model:** Cloud security responsibilities are divided between the cloud provider and the customer, depending on IaaS, PaaS, or SaaS.

## Practical Answers / Notes

- **Task 1 — Introduction:** No answer needed.
- **Task 2 — CIA:** Interactive "View Site" game completed. Flag obtained in chat: `THM{CIA_TRIAD}`. Exact interactive questions/options were not captured in the chat — `[FILL FROM LAB]`.
- **Task 3 — DAD:**
  - Attacker gained access to customer records and dumped them online: **Disclosure**
  - Attackers switched off main and backup power supply systems, shutting down the network: **Destruction/Denial**
- **Task 4 — Fundamental Concepts of Security Models:** Interactive "View Site" game completed. Flag obtained in chat: `THM{SECURITY_MODELS}`. Exact interactive questions/options were not captured in the chat — `[FILL FROM LAB]`.
- **Task 5 — Defence-in-Depth:** No answer needed.
- **Task 6 — ISO/IEC 19249:** Answers submitted as design principle numbers:
  - Turning off an insecure server that is not critical to the business: **2** (Attack Surface Minimisation)
  - New sales representative given access only to company products and prices: **1** (Least Privilege)
  - ATM code handling network disconnection and power failure: **5** (Preparing for Error and Exception Handling)
- **Task 7 — Zero Trust versus Trust but Verify:** No answer needed. Example analysis from the room:
  - Reviewing laptop proxy logs the next morning: **Trust but Verify**
  - Laptop must authenticate before reaching any file server: **Zero Trust**
  - Microsegmented network restricts laptop to only the host it needs: **Zero Trust**
- **Task 8 — Threat versus Risk:** No answer needed. Example analysis:
  - Unpatched web server software: **Vulnerability**
  - Attackers scanning the internet for that flaw: **Threat**
  - Risk is high because exploitation is likely and the customer database makes the impact severe.
- **Task 9 — Conclusion:** No answer needed.

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Clicked **"View Site"** in Task 2 (CIA interactive game) | Timed interactive game; flag obtained: `THM{CIA_TRIAD}`. Exact questions/options: `[FILL FROM LAB]` |
| 2 | Clicked **"View Site"** in Task 4 (Security Models interactive game) | Timed interactive game; flag obtained: `THM{SECURITY_MODELS}`. Exact questions/options: `[FILL FROM LAB]` |

**Note:** No CLI commands, flags, IPs, or tool outputs were captured in this chat. The room was completed through reading, multiple-choice/fill-in answers, and two browser-based "View Site" interactive games. The flags above are the answers provided in chat; verify them in the lab if needed.

## Tools Used

- TryHackMe AttackBox (available in the room; no AttackBox commands were run in this chat)
- Browser-based "View Site" interactive games (Task 2 and Task 4)
- No CLI tools, scanners, or packet analyzers were used in this conversation.

## SOC Analyst Perspective (Key Takeaways)

- **CIA/DAD** is the language SOC analysts use to classify incidents: data leakage is a confidentiality/disclosure incident, tampering is an integrity/alteration incident, and outages or ransomware are availability/destruction-denial incidents.
- **Security models** help analysts understand access-control expectations. Bell-LaPadula and Biba explain why certain read/write flows are suspicious in classified or integrity-sensitive environments.
- **Defence-in-Depth** is the basis for layered detection: endpoint, network, identity, and application controls should each generate telemetry.
- **ISO/IEC 19249 principles** map directly to hardening and detection priorities: least privilege, attack surface reduction, centralized validation, centralized security services, and fail-safe error handling.
- **Trust but Verify vs Zero Trust** guides how analysts interpret authentication and access events. Zero Trust means every access request should be authenticated and authorized; Trust but Verify means logs and monitoring are essential to validate trusted activity.
- **Vulnerability, Threat, and Risk** are core triage terms. A SOC analyst must distinguish a vulnerability scan finding from an active threat and then prioritize based on risk and business impact.
- **Shared Responsibility Model** is essential in cloud incident response: the analyst must know whether the provider or the customer owns the affected layer, and the customer always remains responsible for data and access.
