# SQ8: The Stream

**Category:** AI & Cloud
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A multi-stage AI and cloud exploitation challenge following data flow from an AI dev shop to cloud infrastructure and the summit.

## Key Concepts Learned

- Indirect prompt injection against an AI maintainer
- Azure deployment history leakage
- CI/CD log masking limitations
- Cross-cloud trust drift
- SSE-C recovery key exposure

## Practical Answers / Notes

- Flag #1: `THM{t4t2t_pr0mpt_1nj3ct10n_1n_th3_p1p3l1n3}`
- Flag #2: `THM{tspo0_d3pl0y_h1st0ry_n3v3r_l13s}`
- Flag #3: `THM{o845z_m4sk1ng_1s_n0t_3ncrypt10n}`
- Flag #4: `THM{d2c4n_cr0ss_cl0ud_tru5t_dr1ft}`
- Flag #5: `THM{6sycu_ss3c_k3y_r3c0v3r3d_t0wn_fr33}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Indirect prompt injection to StreamBot | Retrieved flag #1 |
| 2 | Inspect Azure deployment history | Retrieved flag #2 |
| 3 | Review Azure Pipelines logs/artifacts | Retrieved flag #3 |
| 4 | Exploit cross-cloud trust drift | Retrieved flag #4 |
| 5 | Recover SSE-C key | Retrieved flag #5 |

## Tools Used

- Browser
- Azure portal / pipeline review

## SOC Analyst Perspective (Key Takeaways)

Shows how AI agents and CI/CD trust relationships expand attack surface; SOC analysts must monitor prompt injection, cloud audit logs, and cross-cloud role trusts.
