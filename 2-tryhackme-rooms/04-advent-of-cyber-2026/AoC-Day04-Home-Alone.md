# 📅 Advent of Cyber 2026 - Day 4: /home Alone

**Merged AoC File** — combined from `AoC-Day04-Home-Alone.md` and `home-alone-linux-cli.md`

## 🎯 Room Overview

**Goal:** Discover the secret of Christmas past by learning the basics of the Linux Command Line Interface (CLI). Investigate an abandoned server, gather system information, and find hidden files.

**Category:** Linux Fundamentals / System Administration  
**Difficulty:** Easy  
**Time Spent:** 30 mins  
**Date Completed:** December 2026  
**Room Link:** <https://tryhackme.com/room/adventofcyber2026> (Advent of Cyber)

---

## 🧠 Core Concepts Learned (Linux Commands)

### 1. Navigation & Identification

- **`pwd`** (Print Working Directory): Shows the current directory you are in.
- **`ls`** (List): Lists the contents of a directory. `ls -l` for detailed view (permissions, dates), `ls -a` for hidden files.
- **`cd`** (Change Directory): Moves you to another folder (e.g., `cd /var/www/`).
- **`whoami`**: Tells you which user you are currently logged in as.
- **`hostname`**: Prints the name of the machine on the network.

### 2. System Information & Health

- **`uptime -p`**: Shows how long the system has been running in a "pretty" (human-readable) format.
- **`lsb_release -a`**: Displays Linux distribution details (e.g., Ubuntu 24.04).
- **`free -h`**: Shows RAM (memory) usage in human-readable format (MB/GB).
- **`df -h`**: Shows disk space usage in human-readable format.
- **`systemctl status`**: Shows the status of running services (e.g., `systemctl status apache2`).

### 3. File Reading & Piping

- **`cat`**: Prints the contents of a file directly to the terminal.
- **`|` (Pipe)**: Combines commands. E.g., `cat file.txt | less` allows you to scroll through a long file using arrow keys (press `q` to quit).

### 4. Order of Operations

- The logical flow of exploring an unknown directory:
  1. List the contents of your home directory (`ls`)
  2. List the contents of that subfolder (`ls subfolder`)
  3. Change into the subfolder that was listed (`cd subfolder`)
  4. Display the discovered file's contents (`cat file.txt`)

---

## 🕵️ Investigation Walkthrough

### The Scenario

McSkidy logged into an old server (`ECTO1-WEB`) she didn't recognize. Using basic Linux commands, I helped her investigate the machine's history.

### Steps Taken

1. **Orientation:** Used `pwd` and `ls` to see I was in `/home/mcskidy` and found a file named `notes.txt`.
2. **Identification:** Used `whoami` (`mcskidy`) and `hostname` (`ECTO1-WEB`).
3. **Checking Uptime:** Used `uptime -p` and discovered the server had been running unattended for **397 days**.
4. **Reading the Note:** Used `cat notes.txt` to read a developer's log. The log revealed a forgotten project named "ECTO1" with a poor branch system and a TODO list.
5. **Health Check:**
   - `lsb_release -a` showed it was Ubuntu 24.04.
   - `free -h` and `df -h` showed high RAM usage and disk space running low (88% used).
   - `systemctl status` showed the system was "degraded" but `apache2` (web server) was actively running.
6. **Finding the Ghost:** Navigated to `/var/www/ecto1` using `cd`. Found a script file `call-ecto1.sh`.
7. **The Secret:** Used `cat call-ecto1.sh | less` to read the Bash script safely. The script revealed that "ECTO1" was just a fake AI using keyword pattern-matching, and contained the hidden flag.

---

## ✅ Practical Answers / Notes

### Correct Sequence

1. List the contents of your home directory (`ls`)
2. List the contents of that subfolder (`ls subfolder`)
3. Change into the subfolder that was listed (`cd subfolder`)
4. Display the discovered file's contents (`cat file.txt`)

### The Flag

**Flag:** `THM{m3rry_chr1stm4s_mcsk1dy}`

Retrieved from `call-ecto1.sh` using `cat`.

---

## 🛠️ Tools Used

- Linux Terminal

---

## 💡 Key Takeaways

- **Linux CLI is essential:** SOC Analysts must be comfortable navigating Linux servers via terminal, especially when GUI is not available.
- **Logs and Scripts tell stories:** Reading `notes.txt` and `call-ecto1.sh` revealed the entire history of the server.
- **System Health:** Commands like `df -h` and `systemctl status` are crucial for finding misconfigurations (like running out of disk space).
- **Always check `/var/www/`:** It is a common place for web server files and sometimes contains vulnerable or exposed scripts.

### SOC Analyst Perspective

While basic, proficiency in the Linux CLI is non-negotiable for a SOC Analyst. Most servers, SIEMs, and security tools run on Linux. Knowing how to navigate, read logs, and execute scripts via the terminal is required for incident response and threat hunting.
