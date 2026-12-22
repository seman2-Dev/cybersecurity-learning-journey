# Fusion Corp

**Category:** Active Directory / Boot2Root
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Retest an Active Directory environment after claimed patches and recover three user flags via AS-REP Roasting, LDAP enumeration, and `SeBackupPrivilege`.

## Key Concepts Learned

- AS-REP Roasting
- LDAP domain enumeration
- `SeBackupPrivilege` abuse
- `NTDS.dit` extraction
- Pass-the-Hash

## Practical Answers / Notes

- User 1: `THM{c105b6fb249741b89432fada8218f4ef}`
- User 2: `THM{b4aee2db2901514e28db4242e047612e}`
- User 3: `THM{f72988e57bfc1deeebf2115e10464d15}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | AS-REP Roasting and hash cracking | Obtained `lparker` password; read User 1 flag |
| 2 | `ldapdomaindump` | Found `jmurphy` password in LDAP description; read User 2 flag |
| 3 | Abuse `SeBackupPrivilege` to extract `NTDS.dit` | Obtained domain admin hash |
| 4 | Admin shell and read `flag.txt` | Recovered User 3 flag |

## Tools Used

- Impacket
- ldapdomaindump
- Evil-WinRM
- Hashcat/John

## SOC Analyst Perspective (Key Takeaways)

Highlights AD misconfigurations and backup privilege abuse; SOC should monitor AS-REP roasting, LDAP queries, and `NTDS.dit` access.
