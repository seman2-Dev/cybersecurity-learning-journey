# SOC Relevance

- SIEM = daily SOC workspace
- Search skills = investigation speed

# Threat Detection Knowledge Base

## Detection Categories

1. **Signature-based** — known bad hashes/patterns
2. **Behavioral** — unusual activity (parent-child anomalies)
3. **Anomaly-based** — deviation from baseline
4. **Threat intel-based** — IOC matching

## Common Detection Signals

- Encoded PowerShell (`-enc`, `-EncodedCommand`)
- `certutil.exe` downloading from external URL
- `winword.exe` spawning `cmd.exe`
- Failed logon spikes
- DNS queries to DGA domains
- Large outbound transfers

## MITRE ATT&CK Mapping

| Technique | ID |
|-----------|-----|
| Phishing | T1566 |
| PowerShell | T1059.001 |
| Command shell | T1059.003 |
| Ingress tool transfer | T1105 |
| Malicious file | T1204.002 |

## Sigma Rules

Standardized detection rules compatible across SIEMs.

Example: suspicious certutil
```yaml
title: Suspicious Certutil Download
detection:
  selection:
    Image|endswith: 'certutil.exe'
    CommandLine|contains: 'urlcache'
  condition: selection
