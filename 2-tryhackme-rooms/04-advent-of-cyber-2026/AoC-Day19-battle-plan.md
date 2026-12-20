# Battle Plan

**Category:** SOC / Authorised Security Testing  
**Date Completed:** 2026-12-20  
**Room Link:** [FILL FROM LAB]

## Room Overview

This room teaches how authorised testers use a signed brief, scope, evidence, and safe proof to build and report an attack path. It follows an Operation Board scenario where the tester must stay inside scope, prove risk reversibly, restore the system, stop, and report only what the evidence supports.

## Key Concepts Learned

- The difference between an authorised security test and a crime is written permission and scope from the system owner.
- Three critical parts of an assessment brief: **goal**, **scope**, and **stop condition**.
- The six-step tester method: confirm permission, define the goal, gather information, build and test a path, prove impact safely, restore/stop/report.
- Reconnaissance means gathering useful information before active testing, so actions are based on evidence rather than guesses.
- Attack paths should be built from evidence, not guessed.
- Safe proof should be **reversible** and **proportionate**.
- The five parts of a security finding: **Finding**, **Evidence**, **Impact**, **Recommendation**, **Limitation**.
- Out-of-scope systems must be refused even if they appear reachable or interesting.
- A test ends once the agreed proof is recorded and the stop condition is met.

## Practical Answers / Notes

- **Task 1 – Which system is in scope?** `GRID-TRAIN-01`
- **Task 1 – Which part of the brief tells the tester when to stop?** `Stop condition`
- **Task 1 – Does the brief permit testing WAREVILLE-GRID-PROD?** `No`
- **Task 2 – Which step turns the brief into one precise question?** `Define the goal`
- **Task 2 – What should decide the tester's next question?** `Evidence`
- **Task 2 – Which step is reconnaissance?** `Gather information`
- **Task 3 – What is gathering information before active testing called?** `Reconnaissance`
- **Task 3 – Which approved account reaches the training controller?** `test-grid-operator`
- **Task 3 – Which destination receives the three harmless test signals?** `10.10.24.19`
- **Task 4 – What was paused to prove the risk?** `Simulated heartbeat`
- **Task 4 – What must the tester do immediately after the interruption is recorded?** `Restore the heartbeat`
- **Task 4 – Two-word term for the rule that tells you when to stop testing?** `Stop condition`
- **Task 5 – Which part of a finding records what was directly observed?** `Evidence`
- **Task 5 – Which part records what the assessment did not test or prove?** `Limitation`
- **Task 5 – Under which scope label does Techo's production-grid card appear?** `Out of scope`
- **Task 5 – Flag revealed on the operation-closed screen:** `THM{SC0PE_1S_THE_L1NE}` *(as submitted in chat; verify in lab)*

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Open the Operation Board via **View Site** → **Open the operation** | Started the practical scenario and kept the signed brief pinned for scope checks |
| 2 | **Decision 1: Authorise** → select `GRID-TRAIN-01` | Chose the only target named in scope |
| 3 | **Decision 2: Gather Information** → review supplied diagram and training portal | Identified the authorised route and sign-in page without scanning out-of-scope systems |
| 4 | **Decision 3: Build the Path** → use `test-grid-operator` from `TBFC-LAPTOP-07` | Confirmed the approved account can reach the training controller |
| 5 | **Decision 4: Test the Path** → send three harmless test signals to `10.10.24.19` | Confirmed the controller can communicate with the approved assessment listener |
| 6 | **Decision 5: Prove Impact Safely** → pause the simulated heartbeat | Recorded the interruption at 08:14 and demonstrated the impact safely |
| 7 | **Decision 6: Restore and Stop** → restore the heartbeat, record proof, and stop | Returned the system to its original state within the allowed 60 seconds |
| 8 | **Decision 7: Report** → assemble finding using evidence, impact, recommendation, and limitation | Produced a report strictly supported by the recorded evidence |
| 9 | Block Techo's `WAREVILLE-GRID-PROD` card and warn Echo | Refused an out-of-scope production-grid request with no approval |
| 10 | Finish the operation and submit the revealed flag | Completed the room and submitted `THM{SC0PE_1S_THE_L1NE}` *(verify in lab)* |

## Tools Used

- TryHackMe Operation Board
- Signed assessment brief / scope document
- Evidence board and operation record
- No CLI commands or external tools were captured in this chat

## SOC Analyst Perspective (Key Takeaways)

- SOC analysts must always verify authorisation and scope before acting; technical access does not equal permission.
- Evidence should drive investigation and escalation decisions, not assumptions or curiosity.
- When validating risk, prefer the smallest reversible and proportionate action rather than destructive proof.
- Clear stop conditions prevent a controlled test from becoming an uncontrolled incident.
- Reports must separate what was observed from what was inferred, and must include limitations so the owner understands what was not tested.
- Out-of-scope activity, such as testing production grid systems without approval, must be blocked and escalated rather than explored.
