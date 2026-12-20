# Security Analyst Intro

**Category:** SOC / Defensive Security  
**Date Completed:** 2026-12-20  
**Room Link:** <https://tryhackme.com/room/jrsecalystintrouxo>

## Room Overview

This room introduces the Security Operations Centre (SOC) environment, the roles and responsibilities of a defensive security team, and a day in the life of a Security Analyst. It also includes a practical alert-investigation exercise where the analyst identifies, investigates, escalates, and blocks a malicious IP address.

## Key Concepts Learned

- SOC team roles:
  - Security Analyst — first line of defence; monitors and investigates suspicious activity.
  - SOC Engineer — keeps security tools running and configured properly.
  - SOC Manager — runs the team day-to-day and reports to senior management.
  - Incident Responder — brought in for major incidents.
- SOC daily duties include spotting/stopping malware, investigating phishing campaigns, participating in incidents, building detection rules, and training users.
- Security Analyst daily duties include reviewing alerts, joining team discussions, collaborating with other teams, and keeping up with new attack techniques.
- Alert triage and prioritization: important/high-severity tasks should be reviewed first.
- Shift handover context: AD FS Zero-Day, SharePoint Zero-Day, and QR phishing were noted as current threats.
- IP reputation analysis: threat score, Tor exit node status, prior reports, and community reports.
- Escalation notes should include evidence that proves maliciousness, not misleading geolocation data.
- False positive handling: correlate alerts with known issues/change tickets before escalating.
- Practical SOC workflow: identify critical alert, copy malicious IP, investigate with IP Hunter, escalate to the correct person, and block the IP in the firewall.

## Practical Answers / Notes

- Task 1 question: “When the SOC team detect hackers in their network, they hack them back. True or False?”
  - Answer: `False` — not explicitly captured in the chat.
- Task 2 flag after retracing Sam’s working day:
  - `THM{journal_reviewed}`
- Task 3 flag after investigating the alert and stopping the attacker:
  - `THM{until-we-meet-again}`
- Critical alert IP address from the SOC dashboard:
  - `221.181.185.159`
- Critical alerts observed:
  - Successful SSH login from suspicious IP address `221.181.185.159`
  - Unauthorized login attempts from IP address `221.181.185.159` to port `22`
- IP reputation lookup screenshot details:
  - IP: `185.220.101.47`
  - Threat score: `92 / 100`
  - Location: `Frankfurt, DE`
  - Network: `Tor exit node`
  - Prior reports: `4`
  - Community reports: `Brute force`, `Port scan`, `Credential stuffing`
- Escalation note evidence selected:
  - “The address is a known Tor exit node”
  - “The address has a very high threat score”
  - “The address has been identified as malicious”
  - Not selected: “Login came from Frankfurt, DE” — Frankfurt is only the Tor exit node location, not the real attacker location.
- “Lunch Interrupted” alert:
  - Action taken: `FALSE ALARM`
  - Reason: Known issue `IT-4471` — automation account password was rotated yesterday, and scripts using the old password caused 8 failed logins on `APP-SERVER-04` in 3 minutes.

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Open Journal in Task 2 | Opened Sam’s shift log interactive |
| 2 | Work through Sam’s working day stages | Completed the journal scenario and received flag `THM{journal_reviewed}` |
| 3 | Review shift handover and task queue | Identified AD FS Zero-Day, SharePoint Zero-Day, QR phishing, and task prioritization |
| 4 | Drag escalation evidence into the escalation note | Selected known Tor exit node, high threat score, and identified as malicious |
| 5 | Click `FALSE ALARM` on the “Lunch Interrupted” alert | Closed the alert as a false alarm due to known issue `IT-4471` |
| 6 | Open SOC Dashboard: `https://security.tryhackme.thm/alerts` | Viewed open alerts and critical severity alerts |
| 7 | Copy malicious IP `221.181.185.159` from the critical alert | Identified IP associated with unauthorized SSH login attempts |
| 8 | Switch to IP Hunter tab and investigate `221.181.185.159` | Investigated the malicious IP as part of the practical |
| 9 | Escalate the alert to the correct person | Followed SOC escalation workflow |
| 10 | Firewall tab: block IP `221.181.185.159` | Blocked the attacker and received final flag `THM{until-we-meet-again}` |

No CLI commands were captured in this chat; all actions were GUI/interactive TryHackMe room steps.

## Tools Used

- TryHackMe SOC Dashboard
- IP Hunter
- Team Chat
- Firewall tab
- Journal interactive scenario
- IP reputation lookup

## SOC Analyst Perspective (Key Takeaways)

- A SOC Analyst is the first line of defence: monitor alerts, investigate suspicious activity, and escalate when evidence supports malicious activity.
- Triage must be risk-based: prioritize high-severity alerts and important tasks first.
- False positives are common; always correlate alerts with known issues, change tickets, and context before escalating.
- IP reputation and Tor exit node information provide useful context, but geolocation alone can be misleading.
- Escalation notes should contain clear, factual evidence that supports the decision to escalate.
- Containment actions such as blocking a malicious IP are part of the SOC workflow and should be documented.
- Communication, documentation, and continuous learning are essential for defensive security work.
