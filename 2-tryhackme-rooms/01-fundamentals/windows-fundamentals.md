# Windows Fundamentals

**Date Completed:** 2026-12-05
**Category:** Windows Security
**Difficulty:** Easy

## Room Overview

Windows operating system fundamentals for SOC analysts: registry, permissions, Event Viewer, and key Event IDs.

## Learning Objectives

- Understand Windows architecture
- Learn NTFS permissions
- Navigate Registry
- Use Event Viewer effectively

## Key Concepts

1. **NTFS permissions**: Full Control, Modify, Read, Write
2. **Registry hives**: HKLM, HKCU, HKCR, HKU, HKCC
3. **Critical Event IDs**:
   - 4624 — Successful logon
   - 4625 — Failed logon
   - 4688 — Process creation
   - 4720 — User created
   - 7045 — Service installed

## Tools Used

- Event Viewer
- `net user`, `net localgroup`, `tasklist`

## Practical Experience

- Filtered Event Viewer for 4624 and 4625
- Identified a burst of failed logons (possible brute force)
- Listed users and groups with `net` commands

## What I Learned

- Event IDs are the SOC analyst's bread and butter
- Failed logon spikes indicate attacks

## Further Learning Resources

- Windows Security Auditing guide
- Sysmon documentation
