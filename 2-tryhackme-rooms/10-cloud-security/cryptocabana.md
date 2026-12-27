# CryptoCabana

**Category:** Cloud Security / Azure
**Date Completed:** 2026-12-27
**Room Link:** [FILL FROM LAB]

## Room Overview

Hacker Holidays 2026 (Day 9) cloud challenge involving Azure Storage SAS token leakage, hidden blob container discovery, Service Principal credential exposure, and Azure Key Vault secret version history recovery.

## Key Concepts Learned

- Azure Static Web App client-side code review (`app.js`)
- Azure Storage SAS token permissions (`sp=rl` read/list)
- Azure Blob Storage container enumeration
- Azure Service Principal login via Azure CLI
- Azure Key Vault secret shard reconstruction and version history rotation

## Practical Answers / Notes

- Flag: `THM{n0t_ur_k3ys_n0t_ur_c01ns!}`
- Reconstructed from Key Vault shards:
  - `key-shard-1`: `THM{n0t_ur`
  - `key-shard-2` (previous version): `_k3ys_n0t_`
  - `key-shard-3`: `ur_c01ns!}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Inspect `app.js` on `https://cryptocabanaf5scjagc.z13.web.core.windows.net/` | Found hardcoded Azure Storage SAS token (`sp=rl`) |
| 2 | Enumerate storage containers with leaked SAS token | Found `$web`, `backups`, and hidden `vault` container |
| 3 | Download `backup-service-account.json` from `vault` container | Extracted `client_id`, `client_secret`, `tenant_id` |
| 4 | `az account show` | Validated Azure Cloud Shell / CLI access |
| 5 | Azure CLI login with Service Principal + enumerate `ccabana-kv-f5scjagc` Key Vault | Found `key-shard-1`, `key-shard-2`, `key-shard-3`, `master-key` |
| 6 | Inspect previous version of `key-shard-2` (`c922c422...`) | Recovered old shard `_k3ys_n0t_` |
| 7 | Concatenate the three shards | Recovered final flag `THM{n0t_ur_k3ys_n0t_ur_c01ns!}` |

## Tools Used

- Web browser / DevTools
- Azure Portal & Azure Cloud Shell (Bash)
- Azure CLI (`az`)

## SOC Analyst Perspective (Key Takeaways)

Cloud breaches often start with client-side secret leakage and over-permissive storage tokens. SOC analysts should monitor SAS token anomalies, Service Principal logins from unexpected contexts, and repeated Key Vault secret version reads.
