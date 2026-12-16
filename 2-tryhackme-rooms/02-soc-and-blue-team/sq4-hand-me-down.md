# SQ4: Hand-Me-Down

**Category:** Windows Reverse Engineering / Windows Privilege Escalation  
**Date Completed:** 2026-12-16  
**Room Link:** <https://tryhackme.com/room/sq4handmedown>

## Room Overview

This room focuses on investigating a Windows admin jumpbox after a contractor’s monitoring agent was left behind. The objective is to recover the agent’s licence key and determine what the agent really does, ultimately escalating from a plain user account to `SYSTEM`.

## Key Concepts Learned

- Windows service and monitoring-agent analysis
- Extracting secrets from crash dump files
- UTF-16LE / wide-character string extraction
- Environment variables as a source of licence keys and secrets
- Writable service log directories as a privilege-escalation weakness
- “Support/debug mode” triggered by file presence
- Handle inheritance and leaked `SYSTEM` process handles
- `DuplicateHandle` and handle duplication
- Parent-process spoofing and remote-thread injection
- Token inheritance and `NT AUTHORITY\SYSTEM` privilege escalation
- Why local Administrator password recovery was not the intended path

## Practical Answers / Notes

- Logged in to `TBL-JUMP-01` as the recovered non-admin account:
  - Username: `testuser`
  - Password: `Timberline2026!`
- No Administrator password was available or needed. The room explicitly indicates that no admin credentials exist.
- Located a crash dump under:
  - `C:\ProgramData\Timberline Systems\Device Health\crashdumps\`
  - Example: `svchost.exe.4392.dmp`
- Extracted wide-character strings from the dump and searched for the licence key environment variable:
  - `strings -el svchost.exe.4392.dmp | grep -i "TDHA_LICENCE_KEY"`
  - Sysinternals `strings64.exe` can also be used on the target.
- User flag / monitoring agent licence key:
  - `THM{cr4sh_dump5_n3v3r_f0rg3t}`
- Triggered the monitoring agent’s support/debug mode by creating a debug switch file in the writable logs directory:
  - `C:\ProgramData\Timberline Systems\Device Health\logs\TDHADEBUG.log`
- Observed that `TimberlineHealthTray.exe` inherited a handle to a `SYSTEM` process.
- Used System Informer / handle analysis to identify the leaked `SYSTEM` handle, then duplicated it with `DuplicateHandle`.
- Used the duplicated handle to spawn a `SYSTEM`-privileged `cmd.exe` via parent-process spoofing or remote-thread injection.
- After confirming `whoami` returned `nt authority\system`, read the root flag from:
  - `C:\Users\Administrator\Desktop\flag.txt`
- Root flag is instance-specific and must be read from the target after escalation. The expected format is `THM{...}`.
- Important troubleshooting note: `Access Denied` when reading `C:\Users\Administrator\Desktop\flag.txt` means the `SYSTEM` escalation step was not successfully completed.

## Tools Used

- RDP
- Sysinternals Strings
- Sysinternals Handle
- System Informer / Process Hacker
- PowerShell
- C# / P/Invoke for `DuplicateHandle`
- `cmd.exe`
- `icacls`
- `tasklist` / `Get-Process`
- `whoami`

## SOC Analyst Perspective (Key Takeaways)

- Writable service log or data directories are a common privilege-escalation risk and should be monitored and locked down.
- Debug/support modes in vendor agents can create unintended security boundaries and should be reviewed during software assessment.
- Handle duplication, parent-process spoofing, and remote-thread injection are high-value Windows telemetry sources for EDR and SOC detection.
- Crash dumps can contain secrets such as licence keys, tokens, and environment variables; sensitive data should not be persisted in dumps.
- Services running as `SYSTEM` should be treated as high-risk assets, especially when they interact with user-writable paths.
- SOC analysts should correlate process ancestry, handle access, token changes, and service behavior when investigating privilege escalation.
