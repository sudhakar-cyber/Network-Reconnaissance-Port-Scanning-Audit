# Wireshark Packet Analysis Report

> **Status Notice:** `[SIMULATED REFERENCE ANALYSIS]`  
> Because Wireshark/TShark is not executed against live traffic in this environment, this report documents a **synthetic lab packet capture** analysis workflow representing traffic between `192.168.56.10` (Auditor Workstation) and `192.168.56.101` (Isolated Lab Target). Do not intercept real users' credentials or private communications.

## 1. Packet Capture Overview
| Attribute | Simulated Lab Value |
| :--- | :--- |
| **Capture File** | `simulated_lab_traffic.pcapng` (Pending Live Capture) |
| **Interface** | Host-Only Virtual Adapter / Loopback (`127.0.0.1`) |
| **Duration** | ~180 seconds |
| **Total Packets** | 1,248 (Simulated Reference Baseline) |
| **Protocols Observed** | TCP, UDP, DNS, HTTP, TLSv1.2/1.3, FTP, Telnet, ICMP, ARP, SNMP |

## 2. TCP Communication Analysis
- Observed standard **3-way handshakes** (`SYN` → `SYN-ACK` → `ACK`) on ports `21`, `22`, `23`, `80`, `443`, `445`, and `3306`.
- Unfiltered `RST`/`ACK` responses on closed ports indicate host reachability during TCP Connect scans.
- **Filter Used:** `tcp.flags.syn == 1 && tcp.flags.ack == 0`

## 3. UDP Communication Analysis
- Connectionless datagrams observed on `53/udp` (DNS), `123/udp` (NTP), and `161/udp` (SNMP).
- Closed UDP ports returned **ICMP Type 3, Code 3 (Port Unreachable)**.
- **Filter Used:** `udp || icmp.type == 3`

## 4. DNS Traffic Analysis
- Cleartext DNS queries (`A`, `PTR`) sent to `<TARGET_IP>:53/udp` resolving `lab-target.local`.
- **Risk Observation:** Standard DNS lacks encryption/integrity validation; susceptible to spoofing or eavesdropping on shared segments.
- **Filter Used:** `dns`

## 5. HTTP vs. HTTPS Traffic Comparison
| Feature | HTTP (`80/tcp`) | HTTPS (`443/tcp`) |
| :--- | :--- | :--- |
| **Encryption** | None (Plaintext) | TLS 1.2 / TLS 1.3 |
| **Payload Visibility** | Headers, cookies, and POST bodies fully readable in Wireshark | Encrypted `Application Data` frames |
| **Integrity Protection** | None | Authenticated Encryption (AEAD) |
| **Risk Level** | **High** | **Informational** (if modern TLS configured) |

## 6. Protocol Identification & Unencrypted Risks
- **Telnet (`23/tcp`)**: Character-by-character plaintext transmission, exposing lab credentials and commands directly in packet payloads.
- **FTP (`21/tcp`)**: Plaintext `USER` / `PASS` authentication commands visible in TCP streams.
- **HTTP (`80/tcp`)**: Unencrypted login forms and session cookies vulnerable to interception.
- **SNMPv2c (`161/udp`)**: Community strings (e.g., `public`) transmitted in cleartext.

## 7. Suspicious Traffic Identification
- High volume of sequential `SYN` packets from a single source (`192.168.56.10`) targeting multiple destination ports within seconds indicates active **port scanning reconnaissance**.
- Unexpected outbound or broadcast probes (e.g., NetBIOS/LLMNR) should be monitored and disabled where unnecessary.

## 8. Setup Instructions for Live Capture
1. Install Wireshark from https://www.wireshark.org/download.html (include Npcap on Windows).
2. Select your **Loopback** or **Host-Only Virtual Adapter**.
3. Start capture and run your authorized lab Nmap commands against `127.0.0.1` or `<TARGET_IP>`.
4. Save the capture as `lab_capture.pcapng` and apply the filters in [Display_Filters.md](./Display_Filters.md).
