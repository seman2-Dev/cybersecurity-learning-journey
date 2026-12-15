# The Brochure

**Category:** OSINT
**Date Completed:** December 2024
**Room Link:** (Hacker Holidays Event - Internal Challenge)

## Room Overview

A beginner-friendly OSINT challenge requiring you to investigate a digital brochure to find a hidden Instagram account and decode the clues left behind.

## Key Concepts Learned

* **Social Media Pivoting:** Following subtle textual clues ("Find us on Instagram", "VERA") to locate specific social media profiles.
* **Text Extraction & Analysis:** Reading through social media captions to find fragmented pieces of information.
* **Data Decoding:** Combining fragmented Base64 strings and decoding them to reveal plaintext.

## Practical Answers / Notes

* Analyzed the brochure to find hints pointing to a concierge named VERA.
* Located the Instagram account `@veratheconcierge`.
* Extracted Base64 encoded fragments from the captions of the three posts.
* Decoded the combined Base64 string.
* **Flag:** `THM{V3r@_aCC0unt_h4s_b33n_f0und!}`

## Tools Used

* Instagram (Web Browser)
* Base64 Decoder (CyberChef)

## SOC Analyst Perspective (Key Takeaways)

Threat actors often leave breadcrumbs across different platforms. The ability to correlate small pieces of information (like a name or a specific phrase) across multiple social media platforms is vital for gathering intelligence on an organization or an individual during a reconnaissance phase.
