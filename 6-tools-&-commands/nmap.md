# Nmap — Cheat Sheet

## Purpose

Network discovery and port scanning.

## Common Scans

| Command | Purpose |
| --------- | --------- |
| `nmap 10.0.0.0/24` | Discover live hosts |
| `nmap -sS 10.0.0.1` | SYN stealth scan |
| `nmap -sV 10.0.0.1` | Service/version detection |
| `nmap -p- 10.0.0.1` | All ports |
| `nmap -A 10.0.0.1` | Aggressive (OS + version + scripts) |
| `nmap --script vuln` | Vulnerability scan |

## SOC Use Cases

- Asset inventory
- Vulnerability triage
- Attack surface mapping

## Ethical Note

Never scan hosts you don't own or have permission to scan.
