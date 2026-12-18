# Who Turned Out the Lights?

**Category:** Network Traffic Analysis, SOC, Incident Response
**Date Completed:** Dec 15, 2026 (Advent of Cyber 2026 - Day 15)
**Room Link:** <https://tryhackme.com/room/whoturnedoutthelights>

## Room Overview

Learn network traffic analysis with Wireshark by investigating a blackout in Wareville caused by the "GET Bandits." The room covers fundamental packet analysis, reconstructing web conversations, and extracting attacker indicators from PCAP files.

## Key Concepts Learned

- **Network Traffic Fundamentals:** Understanding packets as data envelopes, source/destination IP addressing, protocols (HTTP, DNS, TCP), and PCAP recordings.
- **Wireshark Interface & Filtering:** Navigating the packet list, packet details, and packet bytes panes; using display filters (`http`, `http.request.uri == "/login"`) to isolate relevant traffic.
- **Stream Reconstruction:** Using "Follow > HTTP Stream" to reassemble fragmented packets into readable web conversations.
- **Header & Credential Analysis:** Inspecting `User-Agent` headers to identify anomalous clients and extracting `Authorization` headers (Base64 credentials automatically decoded by Wireshark).
- **Incident Investigation:** Pivoting from web requests to identify unauthorized control panel actions and hidden flags within server responses.

## Practical Answers / Notes

### Task 2: What Is Network Traffic

- **Single "envelope" of data:** `Packet`
- **"From" and "To" information:** `IP address`
- **Saved recording of network traffic (4-letter term):** `PCAP`

### Task 3: Getting Started With Wireshark (`training.pcapng`)

- **Display filter for web traffic:** `http`
- **Column showing destination computer:** `Destination`
- **Single word in page `<title>` (via Follow HTTP Stream):** `welcome`
- **Accepted login credentials:** Extracted from Packet 28 (`GET /login`) via `Hypertext Transfer Protocol` → `Authorization` → `Credentials` line (rejected request was Packet 16 with 401 Unauthorized).

### Task 4: Catching the GET Bandits (`blackout.pcapng`)

- **Attacker User-Agent:** `GET-Bandits/1.0`
- **Page requested to cut the power:** `/admin/blackout`
- **Admin login credentials:** `gridops:black0ut`
- **Flag found (following streams / `/checkin?id=6`):** `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`

## 🛠️ Commands & Steps Used (Wireshark GUI + Optional CLI)

| # | Action / Filter | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Open `training.pcapng` in Wireshark | Load training capture |
| 2 | Display filter: `http` | Isolate web traffic only |
| 3 | Inspect packet list → `Destination` column | Identify destination hosts |
| 4 | Compare Packet 16 (`401 Unauthorized`) vs Packet 28 (`GET /login`) | Failed vs accepted login |
| 5 | Right-click Packet 28 → **Follow → HTTP Stream** | Reconstruct page; `<title>` = `welcome` |
| 6 | Expand `Hypertext Transfer Protocol → Authorization → Credentials` | Extract accepted login credentials |
| 7 | Open `blackout.pcapng` → filter `http` | Focus on blackout traffic |
| 8 | Inspect `User-Agent` header | Attacker UA = `GET-Bandits/1.0` |
| 9 | Filter `http.request.uri == "/admin/blackout"` | Power-cut request; creds `gridops:black0ut` |
| 10 | Follow stream to `/checkin?id=6` | Flag: `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

**Optional CLI equivalents (tshark):**

```bash
# List HTTP requests
tshark -r training.pcapng -Y "http.request" -T fields -e frame.number -e http.request.method -e http.request.uri

# Find attacker User-Agent
tshark -r blackout.pcapng -Y 'http.user_agent contains "Bandits"' -T fields -e http.user_agent

# Find blackout request + auth header
tshark -r blackout.pcapng -Y 'http.request.uri == "/admin/blackout"' -T fields -e http.request.uri -e http.authorization
```

## Tools Used

- Wireshark (Display Filters, Packet Details, Follow HTTP Stream, Packet Bytes)
- TryHackMe Lab Environment (Linux Desktop)

## SOC Analyst Perspective (Key Takeaways)

- **PCAP Analysis is Network CCTV:** Raw packet captures are essential during incident response and post-breach forensics to reconstruct exactly what an attacker did.
- **Triage Through Filtering:** Real-world captures contain massive amounts of noise. Mastering display filters to isolate protocols or URIs (e.g., `/login`, `/admin`) is a core SOC triage skill.
- **Indicator Extraction:** Anomalous `User-Agent` strings and unauthorized `POST`/`GET` requests to sensitive endpoints are high-fidelity alerts for SIEM detection rules.
- **Encoding ≠ Encryption:** Base64 in HTTP `Authorization` headers is trivially reversible. Attackers using cleartext HTTP for admin panels expose credentials in transit, which defenders can read directly in tools like Wireshark.
