# Windows Basics

**Category:** Operating Systems / Windows Fundamentals  
**Date Completed:** 2026-12-17  
**Room Link:** <https://tryhackme.com/room/windowsbasics>

## Room Overview

This room introduces the Windows operating system through a hands-on onboarding scenario at the fictional company TryHatMe. It covers navigating the Windows interface, managing files and applications, checking system information, and using built-in security and monitoring tools.

## Key Concepts Learned

- Windows desktop, taskbar, Start menu, Search, and Task View
- Windows authentication and account types: Guest, Standard, Administrator
- File Explorer and Windows hierarchical folder structure
- System information via Settings > About your PC
- Installing, updating, and uninstalling applications
- Windows Settings vs. Control Panel
- Task Manager tabs: Processes, Performance, Users, Details, Services
- Windows Security sections: Virus & threat protection, Firewall & network protection, App & browser control, Device security
- Windows Defender Firewall network profiles: Domain, Private, Public
- Running a custom Windows Security scan on a folder

## Practical Answers / Notes

- Task 1: No answer needed — acknowledged learning objectives.
- Task 2:
  - Device name: **TryHatMe**
  - Installed RAM: **4.00 GB**
  - Windows Server 2019 Datacenter version: **1809**
  - Flag in `Welcome.txt`: **THM{welcome_to_tryhatme!}**
- Task 3:
  - Flag after installing and running `TryHatMeWelcome`: **THM{your_first_day!}**
  - Country/region setting: **United States**
  - Logged-in account in Task Manager > Users: **Administrator**
  - Affected file name after custom scan: **tryhatmemaldoc.txt**
- Task 4: No answer needed — completed the room.

## Tools Used

- Windows Server 2019 lab machine
- File Explorer
- Windows Settings / About your PC
- Control Panel
- Task Manager
- Windows Security
- Windows Defender Firewall
- TryHatMeWelcome installer
- Microsoft Store (conceptually discussed)

## SOC Analyst Perspective (Key Takeaways)

This room builds foundational endpoint literacy that is essential for a SOC Analyst. Understanding Windows account types, file paths, installed applications, Task Manager processes, Windows Security scans, and firewall profiles helps analysts investigate alerts, verify system baselines, identify suspicious activity, and communicate effectively with endpoint users and administrators. Familiarity with built-in Windows tools is directly useful when triaging malware alerts, reviewing process behavior, checking account permissions, and validating security controls on Windows endpoints.
