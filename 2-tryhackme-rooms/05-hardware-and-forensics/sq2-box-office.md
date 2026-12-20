# SQ2: Box Office

**Category:** File Forensics
**Date Completed:** 2026-12-20
**Room Link:** TryHackMe SQ2 page

## Room Overview

A TryHackMe SideQuest room where The Bandit Yeti sends a video message and the objective is to inspect that video file and recover the hidden code. The room is scoped to the video message only, with no target machine.

## Key Concepts Learned

- File forensics on a provided media file
- Hidden data / steganography-style extraction from a video message
- Following room scope and rules of engagement
- Flag format: `ABC-DEFGH` — three letters, hyphen, five letters, not `THM{...}`
- Optional use of AttackBox for analysis

## Practical Answers / Notes

- Objective: find the code hidden in the Yeti's video message.
- Flag format: `ABC-DEFGH`
- Previously provided answer in this chat: `BCA-BGHCD`
  - Verify this in the lab before submitting.
- Room instructions indicated:
  - Download the task files.
  - “Press play first.”
  - AttackBox can be used if preferred.
- No target machine was in scope; the video file was the scope.

## 🛠️ Commands & Steps Used

No CLI/GUI commands were captured in this chat. Only the room instructions and the answer were discussed.

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | [FILL FROM LAB] | [FILL FROM LAB] |

## Tools Used

- AttackBox — mentioned in the room instructions; not used in this chat
- No other tools were captured in this chat

## SOC Analyst Perspective (Key Takeaways)

- File forensics and media analysis are relevant when suspicious attachments, video messages, or files need to be inspected for hidden content.
- SOC analysts should be able to extract and document hidden indicators from non-standard file types.
- Following scope and rules of engagement is critical: analyze only the authorized file and avoid unnecessary interaction with external systems.
- Reproducible note-taking matters: record the exact steps, tools, and extracted answer so findings can be reviewed or escalated.
