# Packed Light

**Category:** Forensics
**Date Completed:** 2026-12-22
**Room Link:** [FILL FROM LAB]

## Room Overview

Analyze a PCAP containing a keylogger exfiltrating keystrokes one character at a time in HTTP Cookie headers.

## Key Concepts Learned

- Covert channels in HTTP headers
- Cookie-based exfiltration
- Base64 + single-byte XOR decoding
- Reassembling character-by-character exfiltration

## Practical Answers / Notes

- Flag: `THM{V3r4_1s_w4tch1ng_0veR_y0u}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Filter HTTP requests to port `8080` | Found periodic `/` requests |
| 2 | Extract `hotel_sess_state=` Cookie values in order | Collected Base64 chunks |
| 3 | Base64-decode each value | Recovered XOR-encoded characters |
| 4 | XOR with single-byte key `H` | Reassembled the flag |

## Tools Used

- Wireshark
- Base64 decoder
- XOR analysis

## SOC Analyst Perspective (Key Takeaways)

Shows how small periodic beacons and header abuse can hide exfiltration; SOC should monitor regular low-volume outbound HTTP and unusual Cookie values.
