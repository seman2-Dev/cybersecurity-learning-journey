# SOC Relevance

- Detection engineering reduces alert fatigue
- Mapping to ATT&CK = common language with IR teams

# Wireshark — Cheat Sheet

## Purpose

Network protocol analyzer for capturing and inspecting packets.

## Common Filters

| Filter | Purpose |
| -------- | --------- |
| `ip.addr == 10.0.0.1` | Traffic to/from IP |
| `http` | HTTP traffic only |
| `dns` | DNS traffic |
| `tcp.port == 443` | HTTPS traffic |
| `http.request.method == "POST"` | POST requests |
| `tcp.flags.syn == 1` | SYN packets (scan detection) |

## Common Workflow

1. Capture live or open `.pcap`
2. Apply display filters
3. **Follow TCP stream** for full conversation
4. **File → Export Objects** for transferred files

## SOC Use Cases

- Detect port scans (SYN flood)
- Analyze suspicious DNS queries
- Inspect HTTP exfiltration
