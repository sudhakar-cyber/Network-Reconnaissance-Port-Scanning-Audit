# Project 03: Network Reconnaissance & Port Scanning Audit — Project Overview

## 1. Executive Summary
This cybersecurity internship project presents a structured, authorized **Network Reconnaissance & Port Scanning Audit** conducted against an **isolated simulated laboratory environment** (`127.0.0.1` / RFC 1918 private lab placeholders such as `<TARGET_IP>`, e.g., `192.168.56.101`).

> **Important Notice on Evidence Status:**  
> Live Nmap scans and Wireshark packet captures were **not executed** against any external or unauthorized targets. All scan outputs, packet traces, and findings labeled `[SIMULATED]` in this repository represent **synthetic reference artifacts** designed to demonstrate professional reconnaissance methodology, protocol analysis, risk rating, and reporting workflows.

## 2. Project Objectives
1. Perform structured network reconnaissance within an isolated, authorized lab.
2. Execute TCP and UDP port scanning and service identification using Nmap.
3. Conduct service version analysis (`-sV`) and operating system detection (`-O`).
4. Analyze network traffic using Wireshark and targeted display filters.
5. Identify insecure, unencrypted, or legacy network protocols (e.g., FTP, Telnet, HTTP, SMBv1, SNMPv2c).
6. Perform a structured network security risk assessment with CVSS-aligned severity levels.
7. Produce an executive-ready **Network Reconnaissance Findings Report** (PDF) and **Network Findings Register** (Excel).

## 3. Target Environment (Isolated Lab)
| Parameter | Specification |
| :--- | :--- |
| **Environment Type** | Isolated Virtual Lab (Host-Only Network / Loopback) |
| **Authorized Targets** | `127.0.0.1` (Localhost) and `<LAB_SUBNET>` (e.g., `192.168.56.0/24`) |
| **Sample Target Placeholder** | `<TARGET_IP>` (Simulated as `192.168.56.101` in reference examples) |
| **Primary Tools** | Nmap (Network Mapper), Wireshark / TShark |
| **Supporting Tools** | Python 3 (reporting automation, Excel & PDF generation, diagramming) |
| **Authorization Status** | Authorized Lab Simulation Only — Zero Production / Public Targets |

## 4. Key Deliverables
- **01_Project_Documentation/**: Project overview, scope/authorization, and methodology.
- **02_Nmap_Reconnaissance/**: Nmap command reference and clearly labeled simulated scan outputs.
- **03_Wireshark_Analysis/**: Packet analysis report, display filter cheat sheet, and synthetic diagrams/screenshots.
- **04_Security_Findings/**: `Network_Findings_Register.xlsx` and `Risk_Assessment.md`.
- **05_Evidence/**: Organized evidence folders for Nmap and Wireshark visual artifacts.
- **06_Final_Report/**: `Network_Reconnaissance_Audit_Report.pdf` (dark charcoal & neon green theme).
- **README.md**: Complete project guide, reproduction steps, and ethical disclaimer.
