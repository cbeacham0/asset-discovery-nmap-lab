# Asset Discovery & Network Enumeration Lab

## Project Overview

This project demonstrates the asset discovery and network enumeration phase of the vulnerability management lifecycle.

The goal of this lab is to identify live hosts, enumerate open ports, detect exposed services, and document the attack surface before performing vulnerability scanning.

This lab was performed in a controlled virtual environment using Kali Linux as the scanner and Windows/Linux virtual machines as targets.

---

## Objective

Identify and document:

- Live hosts on the lab network
- Open TCP ports
- Running services
- Service versions
- Exposed management protocols
- Initial attack surface
- Recommended next steps for vulnerability scanning

---

## Lab Environment

| System | Role | IP Address | Operating System |
|---|---|---|---|
| Kali Linux | Scanner | 10.10.10.5 | Kali Linux |
| Windows VM | Target | 10.10.10.4 | Windows |
| Linux VM / Metasploitable | Target | 10.10.10.6 | Linux |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing workstation |
| Nmap | Host discovery, port scanning, and service enumeration |
| Windows VM | Target system |
| Linux / Metasploitable | Target system |
| Markdown | Documentation |
| GitHub | Portfolio publishing |

---

## Project Structure

```text
asset-discovery-nmap-lab/
│
├── README.md
│
├── screenshots/
│   ├── 01-kali-ip-address.png
│   ├── 02-network-route.png
│   ├── 03-ping-windows-target.png
│   ├── 04-ping-linux-target.png
│   ├── 05-nmap-ping-sweep.png
│   ├── 06-windows-service-scan.png
│   ├── 07-linux-service-scan.png
│   └── 08-final-results-summary.png
│
├── scans/
│   ├── ping-sweep.txt
│   ├── windows-service-scan.txt
│   ├── linux-service-scan.txt
│   └── full-scan-summary.txt
│
└── notes/
    ├── methodology.md
    ├── findings-summary.md
    └── lessons-learned.md
