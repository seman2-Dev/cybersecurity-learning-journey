# Letter

**Category:** OSINT
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/letter>

## Room Overview

An investigative OSINT challenge where you piece together clues from a damaged envelope, a faded newspaper clipping, and a personal note to uncover a historical figure's identity and a hidden flag.

## Key Concepts Learned

* **Barcode Analysis:** Understanding how to read and interpret postal barcodes (specifically French postal codes).
* **Historical OSINT:** Using search engines to research historical events based on specific dates, locations, and maritime disasters.
* **Correlation of Evidence:** Linking a handwritten note (mentioning a great-grandfather) with a newspaper article to find a specific person.

## Practical Answers / Notes

* Read the barcode on the envelope from right to left to get the postal code: `29760` (Penmarc'h, France).
* Analyzed the newspaper clipping (May 23, 1925) regarding a maritime disaster.
* Read the note mentioning the youngest crew member ("le benjamin").
* Researched the historical crew records to find the youngest member, Yves-Marie Gourlaouen (age 15).
* **Flag:** `THM{Yves-Marie_Gourlaouen_15}`

## Tools Used

* Web Browser (Google Search)
* Barcode Reader

## SOC Analyst Perspective (Key Takeaways)

This room highlights the importance of attention to detail. In a SOC, analysts must often piece together fragmented logs or alerts. Understanding how to research historical context and correlate seemingly unrelated pieces of data (like a physical letter and a historical record) builds strong analytical thinking.
