# Wireshark Display Filters Reference

Use these display filters in Wireshark to analyze authorized lab packet captures (`.pcapng`).

## 1. Host & IP Filtering
| Purpose | Display Filter |
| :--- | :--- |
| Traffic to/from lab target | `ip.addr == 192.168.56.101` |
| Source IP only | `ip.src == 192.168.56.10` |
| Destination IP only | `ip.dst == 192.168.56.101` |
| Conversation between two lab hosts | `ip.addr == 192.168.56.10 && ip.addr == 192.168.56.101` |

## 2. Port & Reconnaissance Detection
| Purpose | Display Filter |
| :--- | :--- |
| TCP SYN packets (scan detection) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| TCP RST responses (closed ports) | `tcp.flags.reset == 1` |
| Specific TCP port (e.g., SSH) | `tcp.port == 22` |
| Specific UDP port (e.g., DNS) | `udp.port == 53` |
| ICMP Port Unreachable (UDP closed) | `icmp.type == 3 && icmp.code == 3` |

## 3. Protocol & Cleartext Risk Analysis
| Purpose | Display Filter |
| :--- | :--- |
| All HTTP requests & responses | `http` |
| HTTP POST requests (form data) | `http.request.method == "POST"` |
| HTTPS / TLS traffic | `tls` |
| TLS Handshake only | `tls.handshake` |
| DNS queries and responses | `dns` |
| FTP control traffic (cleartext) | `ftp` |
| Telnet traffic (cleartext) | `telnet` |
| SNMP traffic | `snmp` |
| SMB file-sharing traffic | `smb || smb2` |
