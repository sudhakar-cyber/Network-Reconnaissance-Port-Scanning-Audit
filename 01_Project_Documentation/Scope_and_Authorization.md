# Scope and Authorization

## 1. Purpose
This document defines the strict operational boundaries, authorized targets, permitted techniques, and prohibited actions for **Project 03: Network Reconnaissance & Port Scanning Audit**.

## 2. Authorized Scope
Only the following isolated laboratory assets are authorized for testing and documentation:

| Asset ID | Target / Placeholder | Environment | Status |
| :--- | :--- | :--- | :--- |
| LAB-01 | `127.0.0.1` | Localhost loopback interface | Authorized (Local) |
| LAB-02 | `<TARGET_IP>` (e.g., `192.168.56.101`) | Isolated Host-Only VM (Simulated Linux/Windows Lab) | Simulated Reference |
| LAB-03 | `<LAB_SUBNET>` (e.g., `192.168.56.0/24`) | Isolated Virtual Network Segment | Simulated Reference |

## 3. Permitted Activities
- Passive and active reconnaissance limited strictly to the isolated lab subnet.
- Non-destructive TCP/UDP port discovery (`-sT`, `-sS`, `-sU`).
- Service version detection (`-sV`) and OS fingerprinting (`-O`).
- Safe, read-only Nmap Scripting Engine (NSE) checks where explicitly approved.
- Packet capture and analysis using synthetic or authorized loopback/lab `.pcapng` files.

## 4. Explicitly Out of Scope (Prohibited)
- Scanning any public IP address, production server, cloud asset, or third-party device.
- Denial-of-Service (DoS), stress testing, or disruptive fuzzing.
- Exploitation, brute-force password attacks, or unauthorized access attempts.
- Intercepting real users' credentials, private communications, or production traffic.
- Executing automated scans against unspecified targets.

## 5. Rules of Engagement & Ethics Statement
All activities in this project adhere to responsible disclosure principles and applicable computer misuse laws. Where live tools (Nmap/Wireshark) are unavailable or not executed against an active VM, findings and outputs are explicitly marked **`[SIMULATED]`** or **`[PENDING LIVE EXECUTION]`**.

## 6. Sign-Off Placeholder
| Role | Name | Date | Signature / Status |
| :--- | :--- | :--- | :--- |
| Auditor / Intern | `[Your Name]` | `2026-12-31` | Authorized Lab Simulation |
| Lab Supervisor / Mentor | `[Mentor Name]` | `[YYYY-MM-DD]` | `[Pending Review]` |
