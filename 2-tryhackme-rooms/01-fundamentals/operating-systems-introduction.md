# Operating Systems Introduction

**Category:** Operating Systems / Linux
**Date Completed:** 2026-12-10
**Room Link:** <https://tryhackme.com/room/operatingsystemsintroduction>

## Room Overview

This room introduces operating system fundamentals, separating kernel and user space, explaining core OS management responsibilities, and providing hands-on exploration of an Ubuntu MATE desktop environment.

## Key Concepts Learned

- **Kernel Space vs. User Space:** Kernel Space has unrestricted access to hardware and system resources; User Space is restricted for security and stability.
- **OS Management Roles:** User Management handles user accounts, authentication, and permissions, while Device Management handles hardware drivers/peripherals.
- **File Systems & Mounts:** Using System Monitor to inspect mounted file systems (e.g., `/dev/root` using `ext4`).
- **Linux User Directories:** Navigating `/home` to identify user directories and exploring files within a user's Documents folder.

## Practical Answers / Notes

- OS space with unrestricted hardware access: `Kernel Space`
- OS responsibility for user accounts/auth/permissions: `User Management`
- Ubuntu MATE version: `1.26.2`
- Allocated memory: `1.9 GiB`
- File system type for `/dev/root`: `ext4`
- Number of user directories in Home: `3` (`alex`, `guest`, `ubuntu`)
- Flag in Alex's `Documents/note.txt`: `THM{new_pc_for_free!}`

## Tools Used

- Ubuntu MATE Desktop Environment
- System Monitor (`About This Computer`, File Systems tab)
- File Manager (Caja)

## SOC Analyst Perspective (Key Takeaways)

SOC analysts must understand OS architecture to analyze endpoint telemetry. Distinguishing kernel vs. user space helps identify privilege escalation and rootkits, while OS user management knowledge is essential when auditing account compromises and permission anomalies.
