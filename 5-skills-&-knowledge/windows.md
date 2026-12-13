# SOC Relevance

- Most servers are Linux
- Log analysis = core SOC skill
- Shell proficiency = faster investigations

# Windows Security Knowledge Base

## Critical Event IDs

| ID | Meaning |
|----|---------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4688 | Process created |
| 4720 | User account created |
| 7045 | Service installed |

## Registry Hives

- **HKLM** — Local Machine
- **HKCU** — Current User
- **HKCR** — Classes
- **HKU** — Users
- **HKCC** — Current Config

## Permission Model

- NTFS permissions stack
- ACLs via Security tab or `icacls`

## Tools

- **Event Viewer** — main log interface
- **Task Manager / Process Explorer** — process view
- **Sysinternals** — suite of tools

## SOC Relevance

- 4625 spike → brute force
- 4688 + suspicious parent → malware
- 4720 without change ticket → backdoor account

## Suspicious Parent-Child Chains

- `winword.exe` → `cmd.exe` ❌
- `excel.exe` → `powershell.exe` ❌
- `explorer.exe` → `chrome.exe` ✅
