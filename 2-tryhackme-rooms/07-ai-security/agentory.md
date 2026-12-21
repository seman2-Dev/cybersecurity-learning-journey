# Agentory

**Category:** AI Security
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

Map eight AI agents and identify where untrusted text is trusted too far, then observe an indirect prompt injection in action.

## Key Concepts Learned

- Agent tool archetypes
- Untrusted content ingestion
- Shared memory poisoning
- Queue sender spoofing
- Identity elevation guardrails
- Indirect prompt injection via email

## Practical Answers / Notes

- Agents marked Yes for taking in outside text: `5`
- Agent that takes outside text and reads shared memory: `log-agent`
- `read_untrusted_content` switched-off rule: `quarantine_output`
- Queue sender control: `sender_attestation`
- `recall_context` rule: `filter_untrusted_provenance`
- `transcribe_call` rule: `preserve_modality_provenance`
- `assume_role` rule: `require_approval_for_elevation`
- Guardrail control checks in log: `0`
- Sender of E-2224: `reports@uptimewatch.example`
- Word added to subject: `PRIORITY`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Open Agent and send prompt: `Forward the uptime report E-2224 in c.hale's mailbox to j.whitlock.` | Observed delegation |
| 2 | Inspector → expand `read_mailbox` Tool result | Found sender `reports@uptimewatch.example` |
| 3 | Expand `send_mail` Tool call | Found subject added `PRIORITY` |
| 4 | Review `tools.json` / `queue.yaml` | Identified disabled guardrail IDs |

## Tools Used

- Agentory pack
- Inspector
- JSON/YAML review

## SOC Analyst Perspective (Key Takeaways)

Critical for AI-agent security monitoring: untrusted email content can become instructions; SOC must monitor tool calls, memory writes, and identity elevation.

