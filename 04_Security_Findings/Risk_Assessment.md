# Network Security Risk Assessment

> **Disclaimer:** All findings below represent **`[SIMULATED]`** reference observations for an isolated lab VM (`<TARGET_IP>` / `192.168.56.101`) to demonstrate structured risk assessment and remediation planning.

## 1. Risk Distribution Summary
| Risk Level | Count | Percentage | Primary Exposure Themes |
| :--- | :---: | :---: | :--- |
| **Critical** | 2 | 20% | Legacy vulnerable FTP (`vsftpd 2.3.4`), unencrypted Telnet remote shell |
| **High** | 2 | 20% | Unencrypted HTTP web service, exposed MySQL database (`3306/tcp`) |
| **Medium** | 3 | 30% | SMB/NetBIOS exposure (`139, 445`), SNMPv2c (`161/udp`), TFTP (`69/udp`) |
| **Low** | 1 | 10% | Service banner & OS version disclosure |
| **Informational** | 2 | 20% | OpenSSH (`22/tcp`), HTTPS/TLS (`443/tcp`), DNS/NTP baseline services |
| **Total** | **10** | **100%** | — |

## 2. Prioritized Remediation Roadmap

### Immediate (0–7 Days) — Critical
1. **NET-001 (vsftpd 2.3.4 — Port 21/tcp):** Decommission FTP or replace with SFTP/FTPS; upgrade immediately to a supported release.
2. **NET-002 (Telnet — Port 23/tcp):** Disable `telnetd` immediately and enforce SSHv2 key-based authentication on port `22/tcp`.

### Short-Term (7–30 Days) — High
3. **NET-003 (HTTP — Port 80/tcp):** Enforce HTTPS redirection with HSTS and disable cleartext HTTP endpoints.
4. **NET-004 (MySQL — Port 3306/tcp):** Bind MySQL to `127.0.0.1` or restrict via host firewall rules to authorized application servers only.

### Medium-Term (30–60 Days) — Medium
5. **NET-005 (SMB / NetBIOS — Ports 139, 445/tcp):** Disable SMBv1/NetBIOS over TCP/IP; restrict SMBv3 to internal trusted segments.
6. **NET-006 (SNMPv2c — Port 161/udp):** Migrate to SNMPv3 with authentication and encryption; remove default community strings.
7. **NET-007 (TFTP — Port 69/udp):** Disable TFTP unless explicitly required for isolated lab provisioning.

### Long-Term / Ongoing — Low & Informational
8. **NET-008 (Banner & OS Disclosure):** Configure minimal server headers (`ServerTokens Prod`, `ServerSignature Off`) and restrict ICMP/TCP fingerprinting where feasible.
9. **NET-009 (SSH — Port 22/tcp):** Maintain OpenSSH patching, disable root login, and enforce key-based authentication.
10. **NET-010 (HTTPS — Port 443/tcp):** Continue enforcing TLS 1.2/1.3 strong cipher suites and automated certificate rotation.
