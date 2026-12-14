# 📅 Advent of Cyber 2026 - Day 1: Who's Home?

## 🎯 Room Overview

**Goal:** Begin the Advent of Cyber 2026 journey by investigating user accounts in Wareville. Learn how to assess user account activity to find out who is lurking in the systems.

**Category:** Blue Team / SOC Fundamentals / Windows Authentication
**Difficulty:** Easy
**Time Spent:** 30 mins

---

## 🧠 Core Concepts Learned

### 1. User Account Assessment

- Understanding how to enumerate and investigate user accounts on a system.
- Differentiating between legitimate users and potential intruders based on account activity.

### 2. Windows Authentication & Logs

- Learning how to read Windows Event Logs (specifically focusing on authentication events).
- Understanding the importance of tracking successful (4624) and failed (4625) logins.

---

## 🕵️ Investigation Walkthrough

### Context

McSkidy is alone in Wareville after a suspicious holiday offer emptied the town. The task was to investigate the systems to identify if anyone else had gained access.

### Steps Taken

1. **Account Enumeration:** Checked the user accounts present on the target Windows machine.
2. **Log Analysis:** Investigated authentication logs to find out if any unauthorized user had logged in.
3. **Identifying the Intruder:** Cross-referenced login times and user activities to pinpoint suspicious activity.

*Note: As per TryHackMe rules, exact flags and step-by-step answers are not shared here, but the methodology and thought process are documented for portfolio purposes.*

---

## 💡 Key Takeaways

- **The SOC Analyst Mindset:** Always question who is accessing a system and when.
- **Logs Don't Lie:** User accounts can be compromised, but the authentication logs will show the footprint of an intruder.
- This room set the perfect foundation for the rest of the Advent of Cyber challenges by introducing the "Wareville" storyline and basic investigative techniques.
