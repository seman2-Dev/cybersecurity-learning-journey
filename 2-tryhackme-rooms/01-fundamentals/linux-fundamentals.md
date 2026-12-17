# Linux Fundamentals

**Category:** Linux
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/linuxfundamentalspart1> (or part 2/3)

## Room Overview

A foundational room covering essential Linux command-line skills needed for navigating the file system and searching for specific data within files.

## Key Concepts Learned

- **File System Navigation:** Using `cd` (change directory) and `ls` (list) to move around the Linux OS.
- **Reading Files:** Using `cat` to output the contents of a file to the terminal.
- **Text Searching:** Using `grep` to search for specific strings or patterns within files.
- **File Searching:** Using the `find` command to locate files based on name or type.

## Practical Answers / Notes

- Navigated the home directory and used `ls` to view folders.
- Identified that `folder4` contained a file.
- Used `cat` to read the file inside `folder4`, finding `Hello World!`.
- Used the command `grep "THM" access.log` to search a large log file for a specific pattern, revealing the flag: `THM{ACCESS}`.

## Tools Used

- Linux Terminal (Bash)

## SOC Analyst Perspective (Key Takeaways)

The command line is a SOC Analyst's primary weapon. Log files on servers are massive, and opening them in a text editor is inefficient. Mastery of `grep` and `find` (or their Windows equivalents like `findstr` and PowerShell commands) is essential for quickly parsing logs, identifying Indicators of Compromise (IoCs), and responding to incidents.
