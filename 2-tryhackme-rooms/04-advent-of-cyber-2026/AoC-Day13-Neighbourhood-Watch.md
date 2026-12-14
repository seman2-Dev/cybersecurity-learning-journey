# 📅 Advent of Cyber 2026 - Day 13: Neighbourhood Watch

## 🎯 Room Overview

**Goal:** Understand how a Security Operations Centre (SOC) uses a SIEM to collect logs, investigate alerts, and distinguish between expected activity, a lead, and a confirmed incident.

**Category:** SOC / SIEM Fundamentals
**Difficulty:** Easy
**Time Spent:** 35 mins

---

## 🧠 Core Concepts Learned

### 1. The Data Hierarchy

* **Event:** A single action that happened on a device or network (e.g., a login, a file opened).
* **Log:** A stored record of one or more events.
* **Alert:** A signal raised when a detection rule flags suspicious activity. *(An alert is a question, not a verdict).*
* **Incident:** A confirmed security problem that requires immediate response.

### 2. Log Sources

* **Host Sources:** Logs generated directly from devices (Laptops, Servers, Grid Controllers).
* **Network Sources:** Logs from devices monitoring traffic (Firewalls, DNS, Proxies).

### 3. The Analyst Workflow

`Thousands of Events` ➡️ *(Detection Rules)* ➡️ `Alerts` ➡️ *(Analyst Investigation)* ➡️ `Confirmed Incident` or `Closed Case`.

---

## 🕵️ Investigation Walkthrough

### 🔍 Checkpoint 1 & 2: Triage the Generator Alert

* **Alert:** "Generator controller accessed" at 08:05.
* **Investigation:** Instead of panicking, I checked the context. I looked at the maintenance schedule.
* **Context Found:** "Daily generator status check: 08:05".
* **Decision:** The time, source, and destination all matched the planned check. I selected **Expected Activity** and closed the alert, recording the maintenance schedule as evidence.

### 🚨 Checkpoint 3 & 4: The Blackout & The Grid Controller

* **Alert:** "Grid controller heartbeat lost" on `GRID-TRAIN-01` (Raised at 08:15).
* **Timeline Analysis:**
  * `08:11` - Routine connection to approved destination (`updates.wareville.local`).
  * `08:12` - Test account sign-in from `TBFC-LAPTOP-07`. (This is context/lead, but not proof of malicious activity by itself).
  * `08:13` - **Red Flag:** Connection to an unapproved bare IP address (`10.10.24.19`) repeated **three times**.
  * `08:14` - **Red Flag:** Heartbeat stopped immediately after the repeated connections.
* **Evidence Pinning:** I pinned the `08:13` event (unapproved destination) and the `08:14` event (heartbeat stopped) as the core evidence explaining *why* the alert needs attention.
* **Decision:** The records show unusual activity but do not prove *who* caused it. Therefore, it is a strong lead, but not a confirmed attack.
* **Action:** **Escalate for investigation**.

### 📝 Checkpoint 5: The Hand-off

* **Affected Asset:** `GRID-TRAIN-01`
* **Useful Observation:** `It contacted an unapproved destination three times before its heartbeat stopped`
* **Next Action:** `Escalate for further investigation`

---

## 💡 Key Takeaways

- **Closing an alert with a stated reason is a successful outcome.** Not every alert is a hack. Recognizing expected activity prevents alert fatigue.
* **Context is King:** Always check approved destinations and maintenance schedules before escalating.
* **Evidence over Assumptions:** During a blackout, do not guess the attacker's identity. A hand-off should only state the facts observed (unapproved destination, lost heartbeat) and escalate the lead for deeper analysis.
