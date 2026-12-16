# What is Networking?

**Category:** Networking
**Date Completed:** 2026-12-10
**Room Link:** <https://tryhackme.com/room/whatisnetworking>

## Room Overview

This introductory room covers the foundational concepts of computer networking, including how devices connect to form networks, the difference between the Internet and the World Wide Web, and how devices are identified and tested on a network.

## Key Concepts Learned

- **Network Nodes & Topologies:** Devices connected together on a network are referred to as nodes, forming private networks or public networks (the Internet).
- **Internet vs. World Wide Web:** The World Wide Web was invented by Tim Berners-Lee and is a service that runs on top of the Internet infrastructure.
- **IP Addressing (IPv4):** "IP" stands for Internet Protocol. IPv4 addresses consist of 4 sections called octets.
- **MAC Addressing:** "MAC" stands for Media Access Control, used to uniquely identify physical devices on a local network.
- **ICMP & Ping:** The `ping` command uses the ICMP protocol to test connectivity and measure round-trip time to a target host.

## Practical Answers / Notes

- Key term for connected devices / network: `Network` / `Nodes`
- Inventor of the World Wide Web: `Tim Berners-Lee`
- Term "IP": `Internet Protocol`
- Section of an IP address: `Octet`
- Sections in an IPv4 address: `4`
- Term "MAC": `Media Access Control`
- Interactive Lab Flag: `THM{YOU_GOT_ON_TRYHACKME}`
- Protocol used by ping: `ICMP`
- Ping syntax: `ping 10.10.10.10`
- Ping 8.8.8.8 Flag: `THM{I_PINGED_THE_SERVER}`

## Tools Used

- Command Line Interface (`ping`)
- TryHackMe Interactive Network Lab

## SOC Analyst Perspective (Key Takeaways)

Understanding IP and MAC addresses is critical for log analysis and network traffic investigation. SOC analysts routinely use ICMP/ping to verify host reachability, detect network scanning activity, and correlate source/destination IPs with MAC addresses during incident triage.

