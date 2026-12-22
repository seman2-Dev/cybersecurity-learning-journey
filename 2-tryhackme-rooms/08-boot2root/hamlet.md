# Hamlet

**Category:** Web / OSINT / Boot2Root
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

A Shakespeare/Hamlet-inspired room exploring an uncommon NLP/linguistic web application with six flags.

## Key Concepts Learned

- WebAnno/NLP application enumeration
- Password wordlist generation
- FTP credential recovery
- Hash cracking with John the Ripper
- Multi-stage flag recovery

## Practical Answers / Notes

- Michael's password: `vnsanctified`
- Flag 1: `THM{1_most_mechanical_and_dirty_hand}`
- Flag 2: `THM{2_ophelia_s_grave}`
- Flag 3: `THM{3_i_was_the_more_deceived}`
- Flag 4: `THM{4_the_murder_of_gonzago}`
- Flag 5: `THM{5_murder_most_foul}`
- Flag 6: `THM{6_though_this_be_madness_yet_there_is_method_in_t}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Build wordlist and test WebAnno login | Found Michael's password `vnsanctified` |
| 2 | Enumerate WebAnno users/roles | Found `ophelia` FTP path |
| 3 | Change Ophelia password and access FTP | Read Flag 3 from `flag` file |
| 4 | Crack `murder` user hash with John the Ripper | Recovered Flag 5 |
| 5 | Follow Shakespeare quote clue | Recovered Flag 6 |

## Tools Used

- WebAnno
- FTP
- John the Ripper
- Wordlists

## SOC Analyst Perspective (Key Takeaways)

Shows how weak password patterns and exposed research apps lead to multi-stage compromise; SOC should monitor unusual WebAnno/FTP access and hash cracking indicators.
