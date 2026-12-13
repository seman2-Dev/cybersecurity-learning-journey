# CyberChef — Cheat Sheet

## Purpose

Web-based multi-tool for encoding, decoding, and data transformation.

## Common Recipes

- **From Base64** — decode base64
- **From Base64 with UTF-16LE** — decode PowerShell `-enc` payloads
- **URL Decode** — decode URLs
- **Extract URLs** — pull all URLs from text
- **Extract IPs** — find IP addresses
- **Defang/Refang** — safe sharing of IOCs
- **To Hex** — hex conversion

## SOC Workflow

1. Paste suspicious data
2. Chain operations (drag-and-drop)
3. Inspect "Output" pane
4. **Magic** operation auto-detects encoding

## Example: Decoding PowerShell

Input: `SQBFAFgAIAAoAE4AZQB3AC0ATwBiAGoAZQBjAHQA...`
Recipe: From Base64 → UTF-16LE decode → `IEX (New-Object...`

## SOC Relevance

- Essential for phishing and malware analysis
- No install needed (browser-based)
