# Methodology

This lab followed a basic vulnerability management discovery workflow.

## Steps Performed

1. Verified the Kali Linux scanner IP address.
2. Verified the Kali Linux routing table.
3. Identified the Windows target IP address.
4. Identified the Linux target IP address.
5. Tested connectivity from Kali to the Windows target.
6. Tested connectivity from Kali to the Linux target.
7. Performed Nmap host discovery across the lab subnet.
8. Conducted service enumeration against the Windows target.
9. Conducted service enumeration against the Linux target.
10. Documented discovered hosts, ports, services, and risk notes.

## Scope

This project was performed in a controlled lab environment using virtual machines.

No exploitation was performed. The purpose of this lab was to identify assets and exposed services before vulnerability scanning.

## Tools Used

- Kali Linux
- Nmap
- Windows VM
- Linux VM / Metasploitable
- Markdown
- GitHub

## Vulnerability Management Relevance

Asset discovery is the first step in the vulnerability management lifecycle. Before an organization can scan, prioritize, or remediate vulnerabilities, it must first understand what systems are present and what services are exposed.
