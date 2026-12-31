# Project 03: Network Reconnaissance & Port Scanning Audit

![Status](https://img.shields.io/badge/Status-Complete%20(Simulated%20Lab)-00E676?style=for-the-badge)
![Tools](https://img.shields.io/badge/Tools-Nmap%20%7C%20Wireshark-1A1D24?style=for-the-badge)
![Scope](https://img.shields.io/badge/Scope-Authorized%20Lab%20Only-blue?style=for-the-badge)

A complete cybersecurity internship project demonstrating **authorized network reconnaissance, port scanning, service/OS identification, Wireshark packet analysis, risk assessment, and executive security reporting** in an isolated laboratory environment.

> **Evidence Status Notice:**  
> Live Nmap scans and Wireshark packet captures were **not executed** against any external or production targets. All scan outputs, packet traces, and findings are clearly labeled **`[SIMULATED]`** reference artifacts for educational and internship submission purposes.

---

## 1. Objectives
1. Demonstrate structured network reconnaissance in an isolated lab (`127.0.0.1` / `<TARGET_IP>`).
2. Perform TCP and UDP port discovery using Nmap.
3. Execute service version detection (`-sV`) and OS detection (`-O`).
4. Analyze network protocols and unencrypted traffic risks with Wireshark.
5. Classify discovered exposures into a structured Findings Register (Critical to Informational).
6. Deliver an executive-ready **Excel Findings Register** and **PDF Audit Report**.

## 2. Tools & Technologies
- **Nmap** — Port discovery, service version detection, OS fingerprinting.
- **Wireshark / TShark** — Packet capture inspection and display filter analysis.
- **Microsoft Excel / OpenPyXL** — Findings Register with formulas and conditional formatting.
- **PDF Reporting** — Professional dark charcoal & neon green audit report.

## 3. Project Folder Structure
```text
Network-Reconnaissance-Port-Scanning-Audit/
├── 01_Project_Documentation/
│   ├── Project_Overview.md
│   ├── Scope_and_Authorization.md
│   └── Methodology.md
├── 02_Nmap_Reconnaissance/
│   ├── Nmap_Commands.md
│   ├── TCP_Scan_Results.txt
│   ├── UDP_Scan_Results.txt
│   ├── Service_Version_Results.txt
│   └── OS_Detection_Results.txt
├── 03_Wireshark_Analysis/
│   ├── Packet_Analysis_Report.md
│   ├── Display_Filters.md
│   └── Screenshots/
├── 04_Security_Findings/
│   ├── Network_Findings_Register.xlsx
│   └── Risk_Assessment.md
├── 05_Evidence/
│   ├── Nmap_Screenshots/
│   └── Wireshark_Screenshots/
├── 06_Final_Report/
│   └── Network_Reconnaissance_Audit_Report.pdf
└── README.md
```

## 4. Key Simulated Findings Summary
| Severity | Count | Examples |
| :--- | :---: | :--- |
| **Critical** | 2 | Legacy `vsftpd 2.3.4` (`21/tcp`), Unencrypted `telnetd` (`23/tcp`) |
| **High** | 2 | Unencrypted HTTP (`80/tcp`), Exposed MySQL (`3306/tcp`) |
| **Medium** | 3 | SMB/NetBIOS (`139, 445/tcp`), SNMPv2c (`161/udp`), TFTP (`69/udp`) |
| **Low** | 1 | Service Banner & Version Disclosure |
| **Informational** | 2 | OpenSSH (`22/tcp`), HTTPS/TLS (`443/tcp`) |

## 5. How to Reproduce the Authorized Lab Exercise
1. Set up an isolated Host-Only virtual network (e.g., VirtualBox/VMware `192.168.56.0/24`) or use `127.0.0.1`.
2. Install **Nmap** (https://nmap.org/download.html) and **Wireshark** (https://www.wireshark.org/download.html).
3. Run the non-destructive commands documented in [Nmap_Commands.md](./02_Nmap_Reconnaissance/Nmap_Commands.md) replacing `<TARGET_IP>` with your lab VM IP.
4. Capture traffic in Wireshark on the Host-Only or Loopback interface and apply filters from [Display_Filters.md](./03_Wireshark_Analysis/Display_Filters.md).
5. Save genuine outputs into `02_Nmap_Reconnaissance/` and screenshots into `05_Evidence/`.

## 6. Ethical & Legal Disclaimer
This project is strictly for **educational and authorized laboratory use**. Never scan, probe, or capture traffic from public IP addresses, production systems, or third-party networks without explicit written permission from the asset owner.
