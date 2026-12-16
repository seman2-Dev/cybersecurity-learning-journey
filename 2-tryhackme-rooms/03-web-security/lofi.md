# Lofi

**Category:** Web Security  
**Date Completed:** December 11  
**Room Link:** <https://tryhackme.com/room/lofi>

## Room Overview

This room introduces the fundamentals of Local File Inclusion (LFI) and path traversal vulnerabilities on a Linux web server. By exploiting an insecure file inclusion parameter, the objective is to traverse the filesystem and read a flag stored in the root directory.

## Key Concepts Learned

- **Local File Inclusion (LFI):** Exploiting unvalidated user input passed to file inclusion functions (e.g., PHP `include`) to load local files on the server.
- **Directory / Path Traversal:** Using `../` sequences to climb up the web root directory to the filesystem root (`/`).
- **URL Query Parameter Manipulation:** Passing traversal payloads through GET parameters (e.g., `?page=`).
- **PHP Stream Wrappers:** Using `php://filter/convert.base64-encode/resource=...` as an alternative technique to read files when direct inclusion is restricted or causes encoding issues.
- **Command-Line URL Handling in Bash:** Recognizing that special URL characters (`?`, `&`) must be properly quoted in the shell to prevent Bash syntax errors (`syntax error near unexpected token`).

## Practical Answers / Notes

- **Lab Setup:**
  - Attacker Machine (AttackBox) IP: `10.48.157.183`
  - Target Lab Machine IP: `10.48.176.13`
- **Target URL:** `http://10.48.176.13/`
- **Exploitation Steps:**
  1. Deployed both the vulnerable Lab Machine and the TryHackMe AttackBox.
  2. Identified the vulnerable file inclusion parameter (`?page=`) on the web application.
  3. Tested path traversal to climb to the root filesystem (`/etc/passwd` and root directory).
  4. Requested the flag directly from the root directory:

     ```bash
     curl "http://10.48.176.13/?page=../../../../flag.txt"
