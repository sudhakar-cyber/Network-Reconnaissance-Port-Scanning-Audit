# Network Reconnaissance & Port Scanning Methodology

## 1. Framework Alignment
This audit follows industry-standard reconnaissance phases inspired by:
- **PTES** (Penetration Testing Execution Standard) — Pre-engagement & Intelligence Gathering
- **NIST SP 800-115** — Technical Guide to Information Security Testing and Assessment
- **OWASP / CIS Controls** — Asset inventory and attack surface reduction

## 2. Six-Phase Auditing Workflow

### Phase 1: Pre-Engagement & Scope Verification
- Confirm written authorization and verify target IP ranges belong strictly to `127.0.0.1` or an isolated RFC 1918 host-only lab network.
- Confirm Nmap and Wireshark availability and baseline network connectivity.

### Phase 2: Host & Port Discovery (TCP & UDP)
- Perform TCP connect/SYN discovery across common and extended port ranges.
- Perform targeted UDP discovery on high-value services (DNS, SNMP, NTP, DHCP, TFTP).
- Record open, closed, and filtered port states.

### Phase 3: Service Version & OS Detection
- Probe open ports with `-sV` to extract service banners, software names, and versions.
- Run `-O` OS detection to identify operating system family and probable kernel/build.
- Correlate exposed versions with known security weaknesses and end-of-life status.

### Phase 4: Packet Capture & Traffic Analysis (Wireshark)
- Analyze synthetic or authorized lab `.pcapng` captures.
- Inspect TCP 3-way handshakes, UDP stateless datagrams, DNS queries, and HTTP vs. HTTPS traffic.
- Apply targeted display filters to surface plaintext credentials, insecure protocols, and anomalous traffic patterns.

### Phase 5: Risk Assessment & Findings Classification
- Consolidate all discovered exposures into a structured Findings Register.
- Assign severity ratings (**Critical, High, Medium, Low, Informational**) based on likelihood and business impact.
- Clearly distinguish `[SIMULATED]` reference data from `[LIVE]` lab observations.

### Phase 6: Reporting & Remediation Planning
- Produce an executive summary, technical evidence package, Excel Findings Register, and final PDF Audit Report.
- Provide prioritized, actionable mitigation steps mapped to each finding.

## 3. Severity Rating Matrix
| Risk Level | Score Range | Definition |
| :--- | :--- | :--- |
| **Critical** | 9.0 – 10.0 | Immediate risk of remote compromise, plaintext admin access, or severe data breach. |
| **High** | 7.0 – 8.9 | Significant exposure of sensitive data or unencrypted services easily abused on LAN. |
| **Medium** | 4.0 – 6.9 | Misconfigurations or information disclosure that aid further attacks. |
| **Low** | 0.1 – 3.9 | Minor hardening gaps with limited standalone impact. |
| **Informational** | 0.0 | Baseline observations, open standard services, or best-practice notes. |
