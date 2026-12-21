# Casing the Joint

**Category:** Networking / Reconnaissance / Port Scanning  
**Date Completed:** 2026-12-21  
**Room Link:** (https://tryhackme.com/room/nmap-aoc2026-qd4d569xun)

## Room Overview

Advent of Cyber 2026 Day 20 room focused on using Nmap and Netcat to enumerate a compromised power-grid server, identify hidden services, perform UDP scanning, and use port knocking to unlock a gated control channel.

## Key Concepts Learned

- Basic TCP port scanning with `nmap` and interpreting open/closed/filtered states.
- Scanning all 65,535 TCP ports with `-p-` to find services on unusual ports.
- Service and version detection with `-sV`.
- Banner grabbing with Netcat (`nc`) to read raw service banners and leaked information.
- UDP scanning with `nmap -sUVC` and why UDP scanning behaves differently from TCP.
- Port knocking as a firewall technique: a specific ordered sequence of connection attempts temporarily opens a gated port.
- Importance of command accuracy and timing during port-knock sequences.
- Recognizing information leakage in service banners and web dashboards.

## Practical Answers / Notes

- Initial `nmap` scan showed **4 open TCP ports**: `22/tcp`, `80/tcp`, `3000/tcp`, `8080/tcp`.
- Full TCP scan with `-p-` showed `1225/tcp filtered` in addition to the initial open ports.
- Port `8080` service version: **GridManager/1.6.1**.
- Port `3000` Techo-Relay banner leaked flag: **`THM{b4nd1t_c0mms_l3ak3d}`**.
- Dashboard on port `80` contained a hint about a UDP service on port `40311`.
- UDP scan of `40311` revealed the knock sequence: **`24,12,2026`**.
- Correct knock sequence opened TCP port: **`1225`**.
- Final flag from the service on port `1225`: **`[FILL FROM LAB]`** — not captured in the chat.
- A typo in the knock command (`-p 202 6` instead of `-p 2026`) caused the knock sequence to fail and port `1225` remained `filtered`.
- Correcting the knock command to use `-p 2026` and then connecting to port `1225` was the required path to the final flag.

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `nmap MACHINE_IP` | Default TCP scan; identified 4 open ports: 22, 80, 3000, 8080. |
| 2 | `nmap -p- MACHINE_IP` | Full TCP port scan; found `1225/tcp filtered` and confirmed the other open ports. |
| 3 | `curl http://MACHINE_IP` | Read the Power Grid Operations Dashboard; found hint about UDP port `40311`. |
| 4 | Browser: right-click page → View Source | Inspected dashboard source; saw notice: “grid relay still broadcasting on UDP 40311, kill it later”. |
| 5 | `nmap -sV -p 8080 MACHINE_IP` | Service/version detection on port 8080; returned `GridManager/1.6.1`. |
| 6 | `nc MACHINE_IP 3000` | Banner grab on port 3000; Techo-Relay banner revealed `THM{b4nd1t_c0mms_l3ak3d}`. |
| 7 | `sudo nmap -sUVC -p 40311 MACHINE_IP` | UDP scan with version detection/default scripts; Grid Relay Beacon revealed knock sequence `24,12,2026`. |
| 8 | `nmap -Pn -n -p 24 MACHINE_IP && nmap -Pn -n -p 12 MACHINE_IP && nmap -Pn -n -p 2026 MACHINE_IP` | Correct port-knock sequence in order: 24 → 12 → 2026. |
| 9 | `nmap -p 1225 MACHINE_IP` | Verify gated port opened after successful knock. |
| 10 | `nc MACHINE_IP 1225` | Connect to unlocked control channel; final flag: `[FILL FROM LAB]`. |
| 11 | `nmap -Pn -n -p 24 10.49.156.244 && -Pn -n -p 12 10.49.156.244 && nmap -Pn -n -p 202 6 10.49.156.244` | Actual command with errors: missing `nmap` before second scan and typo `202 6`; knock failed. |
| 12 | `nmap -p 1225 10.49.156.244` | Checked port 1225; still `filtered`. |
| 13 | `nmap -Pn -n -p 24 10.49.156.244 && nmap -Pn -n -p 12 10.49.156.244 && nmap -Pn -n -p 202 6 10.49.156.244` | Retried knock; still had typo `202 6`, so port 1225 remained filtered. |
| 14 | `nmap -p 1225 10.49.156.244` | Rechecked port 1225; still `filtered`. |
| 15 | `timeout 15 nc 10.49.156.244 1225 \| tee port1225.txt` | Attempted Netcat connection to port 1225; output was `Terminated` because port was still filtered. |
| 16 | `cat port3000.txt` | Read saved port 3000 banner; confirmed flag `THM{b4nd1t_c0mms_l3ak3d}`. |
| 17 | `nmap -Pn -n -p 24 10.49.156.244 && nmap -Pn -n -p 12 10.49.156.244 && nmap -Pn -n -p 2026 10.49.156.244` | Corrected knock command using `2026`; recommended to open port 1225. |
| 18 | `nmap -p 1225 10.49.156.244` | Verify port 1225 after corrected knock. |
| 19 | `nc 10.49.156.244 1225` | Connect to port 1225 to retrieve final flag: `[FILL FROM LAB]`. |

## Tools Used

- Nmap
- Netcat (`nc`)
- `curl`
- Web browser / View Source
- Shell utilities: `timeout`, `tee`, `cat`

## SOC Analyst Perspective (Key Takeaways)

- Port scanning and service version detection are core recon skills for identifying exposed services and outdated software that may map to known CVEs.
- Banner grabbing shows why SOC analysts must treat service banners as potential data-leak sources; cleartext banners can expose credentials, flags, or internal operational details.
- UDP scanning is slower and less definitive than TCP scanning, so analysts should understand when to use `-sU` and how to interpret “open” UDP responses.
- Port knocking is a firewall-access mechanism that can appear in logs as a sequence of connection attempts; SOC analysts should recognize suspicious or repetitive port-hit patterns.
- Small command errors such as `-p 202 6` instead of `-p 2026` can break security workflows; accurate command execution and verification are essential during incident response and reconnaissance.
- In a real SOC, findings like this room’s hidden control channel would feed into asset inventory, vulnerability management, firewall review, and threat-hunting hypotheses.
