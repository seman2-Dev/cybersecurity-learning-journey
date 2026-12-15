# 📅 Advent of Cyber 2026 - Day 1: Who's Home?

## 🎯 Room Overview

**Goal:** Begin the Advent of Cyber 2026 journey by investigating user accounts in Wareville. Learn how to assess user account activity and identify who may be accessing the systems.
**Category:** Blue Team / SOC Fundamentals / Windows Authentication / Endpoint Security
**Difficulty:** Easy
**Date Completed:** December 2026
**Time Spent:** 30 mins
**Room Link:** <https://tryhackme.com/room/adventofcyber2026> (Advent of Cyber)

---

## 🧠 Core Concepts Learned

### 1. Operating System Basics

- The Operating System (OS) acts as the bridge between computer hardware and software.
- The OS manages system resources and provides the environment in which applications run.

### 2. Windows User Accounts and Groups

- Understanding how to enumerate and investigate user accounts on a Windows system.
- Distinguishing between Standard Users and Administrators.
- The **Administrators** group grants its members elevated privileges and broad control over the system.
- Differentiating legitimate users from potentially suspicious or unauthorized accounts.

### 3. Windows Authentication and Event Logs

- Using **Event Viewer** to review account activity, account creation events, and login records.
- Understanding the importance of monitoring authentication events:
  - **Event ID 4624:** Successful logon.
  - **Event ID 4625:** Failed logon.
- Reviewing login activity can help identify unusual or unauthorized access.

---

## 🕵️ Investigation Walkthrough

### Context

McSkidy is alone in Wareville after a suspicious holiday offer emptied the town. The task was to investigate the Windows systems and determine whether anyone else had gained access.

### Steps Taken

1. **Account Enumeration:** Checked the user accounts present on the target Windows machine.
2. **Account and Group Review:** Examined account types and group membership to distinguish standard users from administrators.
3. **Log Analysis:** Used Event Viewer to investigate authentication activity, including successful and failed logons.
4. **Identifying the Imposter:** Cross-referenced account information and system activity to identify the suspicious account.
5. **Remediation:** Identified the imposter account `betti_user` and disabled it through Local Users and Groups.

---

## 📝 Practical Answers / Notes

| Question | Answer |
| --- | --- |
| What tells hardware what to do? | Operating System (OS) |
| Which group gives an account full control? | Administrators |
| Which tool shows a record of system events? | Event Viewer |
| What Event ID indicates a successful login? | 4624 |
| Employee of the Month / New Intern? | Vihari / Buzz |

**Flag:** `THM{b3tt1_d4ngs_l0ck3d_0ut}`

**Finding:** The flag was obtained by identifying and disabling the imposter account `betti_user` in Local Users and Groups.

---

## 🛠️ Tools Used

- **Local Users and Groups (Windows MMC):** Enumerating and managing local user accounts and groups.
- **Event Viewer:** Reviewing Windows event records, including authentication activity.

---

## 💡 SOC Analyst Perspective & Key Takeaways

- **The SOC Analyst Mindset:** Always question who is accessing a system, when they are accessing it, and whether their activity is expected.
- **Account Monitoring:** Regularly review user accounts and group memberships to detect suspicious accounts and unauthorized privilege assignments.
- **Log Analysis:** Monitor Windows authentication events. Event ID 4624 records successful logons, while Event ID 4625 records failed logons.
- **Detection and Response:** Correlating account information with event logs can help identify unauthorized access. Suspicious accounts should be investigated and handled according to the organization's incident response process.
- This room provided a foundation for the Advent of Cyber challenges by introducing the Wareville storyline and basic Windows account investigation techniques.
