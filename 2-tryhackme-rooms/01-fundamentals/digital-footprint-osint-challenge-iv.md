# Digital Footprint (OSINT Challenge IV)

**Category:** OSINT
**Date Completed:** December 2024
**Room Link:** <https://tryhackme.com/room/osintchallengeiv>

## Room Overview

A comprehensive OSINT room requiring you to investigate a company's digital footprint using images, internet archives, geographical landmarks, and hidden document metadata.

## Key Concepts Learned

* **Image Metadata Analysis:** Using `exiftool` to find geolocation data and device information.
* **Wayback Machine/WARC Files:** Searching internet archives and understanding Web ARChive (WARC) file timestamps.
* **Geolocation & Landmark Identification:** Using Google Lens and Google Maps to identify locations based on visual clues in images.
* **Document Metadata Extraction:** Unzipping `.odt` files to read internal XML metadata for usernames.

## Practical Answers / Notes

* **Task 1:** Identified the city as Johannesburg using the ADT security sticker and image metadata.
* **Task 2:** Found the website's first publish date in the Internet Archive WARC files: `20160210224602`.
* **Task 3:** Identified the landmark as The Spire in Dublin, and the building to the right as the General Post Office. **Flag:** `THM{General Post Office}`.
* **Task 4:** Extracted the `.odt` file to find the username `markwilliams7243` in `meta.xml`. Searched the username online to find a YouTube channel containing the final flag: `THM{Y0u_f0und_7h3_fin4l_fl4g!}`.

## Tools Used

* ExifTool
* Internet Archive (Wayback Machine)
* Google Lens / Google Maps
* Command Line (`unzip`, `cat`)

## SOC Analyst Perspective (Key Takeaways)

Threat actors use OSINT to profile organizations before an attack (Reconnaissance). SOC analysts must understand what data their organization is leaking publicly—whether it's metadata in uploaded documents, historical website versions, or employees' usernames across social media—to reduce the attack surface.
