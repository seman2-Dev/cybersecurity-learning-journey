# 📅 Advent of Cyber 2026 - Day 13: Neighbourhood Watch

## 🎯 Room Overview

**Goal:** Understand how a Security Operations Centre (SOC) uses a SIEM to collect logs, investigate alerts, and distinguish between normal activity, a lead, and a confirmed incident.

**Tools Used:** SIEM (Wareville Watch interface)

---

## 🧠 Core Concepts Learned

### 1. The Data Hierarchy

* **Event:** A single action that happened (e.g., a login, a file opened).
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

### 🔍 Checkpoint 1: Triage the Generator Alert

* **Alert:** "Generator controller accessed" (08:05)
* **Context:** Checked the maintenance schedule. The access matched a scheduled daily check.
* **Decision:** **Expected Activity** (Closed the alert with the schedule as evidence).

### 🚨 Checkpoint 2 & 3: The Blackout & The Grid Controller

* **Alert:** "Grid controller heartbeat lost" on `GRID-TRAIN-01` (08:15).
* **Investigation Timeline:**
  * `08:11` - Routine connection to approved destination (`updates.wareville.local`).
  * `08:12` - Test account login (context, but not necessarily malicious).
  * `08:13` - **Red Flag:** Connection to an unapproved destination (`10.10.24.19`) repeated **three times**.
  * `08:14` - **Red Flag:** Heartbeat stopped immediately after the repeated connections.
* **Decision:** Because the evidence showed unusual behavior but did not prove *who* caused it or *how*, it could not be declared a confirmed attack.
* **Action:** **Escalate for investigation**.

### 📝 Checkpoint 4: The Hand-off (Building the Report)

The hand-off note must separate **observations** from **conclusions**.

* **Affected Asset:** `GRID-TRAIN-01`
* **Useful Observation:** `It contacted an unapproved destination three times before its heartbeat stopped`
* **Next Action:** `Escalate for further investigation`

---

## 🚩 The Flag

*(Note: The flag appears on the final screen after submitting the hand-off note).*
**Flag:** `THM{...}` *(Replace with your actual flag)*

---

## 💡 Key Takeaway

Closing an alert with a stated reason (like matching a maintenance schedule) is a successful outcome. Furthermore, during an investigation, **do not guess the attacker's identity**. A hand-off should only state the facts observed (unapproved destination, lost heartbeat) and escalate the lead for deeper network and host log analysis.
