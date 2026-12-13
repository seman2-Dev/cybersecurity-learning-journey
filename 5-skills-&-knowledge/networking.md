# Networking Knowledge Base

## Fundamentals

- **OSI Model:** Physical, Data Link, Network, Transport, Session, Presentation, Application
- **TCP/IP Model:** Link, Internet, Transport, Application
- **TCP vs UDP:** Connection-oriented vs connectionless
- **TCP 3-way handshake:** SYN → SYN-ACK → ACK

## Protocols

| Protocol | Port | Purpose |
| ---------- | ------ | --------- |
| SSH | 22 | Secure remote login |
| HTTP | 80 | Web (unencrypted) |
| HTTPS | 443 | Web (encrypted) |
| DNS | 53 | Name resolution |
| FTP | 21 | File transfer |

## DNS

- Recursive vs iterative queries
- A, AAAA, CNAME, MX, TXT records
- Tools: `nslookup`, `dig`

## HTTP

- Methods: GET, POST, PUT, DELETE, HEAD, OPTIONS
- Status codes: 2xx success, 3xx redirect, 4xx client error, 5xx server error

## SOC Relevance

- Network traffic anomalies = attack signals
- Port scan detection via TCP handshake patterns
- DNS exfiltration detection
