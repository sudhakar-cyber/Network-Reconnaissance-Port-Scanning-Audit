# Nmap Reconnaissance Command Reference

> **Safety Notice:** Always replace `<TARGET_IP>` with your explicitly authorized isolated lab IP (e.g., `127.0.0.1` or a Host-Only VM in `192.168.56.0/24`). Never scan public or production targets without written authorization.

## 1. Tool Installation Check
```powershell
# Windows (after installing Nmap from https://nmap.org)
nmap --version
```
*If Nmap is not yet installed on Windows, download the official installer from https://nmap.org/download.html and include Npcap during setup.*

---

## 2. TCP Port Discovery
**Purpose:** Identify open TCP ports and reachable services on the authorized target.

```bash
# Unprivileged TCP Connect Scan (top 1000 ports)
nmap -sT -T3 -p- --open -oN TCP_Scan_Results.txt <TARGET_IP>

# Privileged TCP SYN (Half-Open) Scan (faster, stealthier; requires Admin/root)
nmap -sS -T3 --top-ports 1000 --open -oN TCP_Scan_Results.txt <TARGET_IP>
```
**Expected Output:** Table listing `PORT`, `STATE` (`open`/`closed`/`filtered`), and default `SERVICE` name.

---

## 3. UDP Port Discovery
**Purpose:** Discover connectionless UDP services (e.g., DNS 53, NTP 123, SNMP 161, TFTP 69) often missed by TCP-only scans.

```bash
# Targeted UDP scan of common services (requires Admin/root)
nmap -sU --top-ports 50 -T3 --open -oN UDP_Scan_Results.txt <TARGET_IP>
```
**Expected Output:** Ports marked `open` or `open|filtered` (UDP does not send a handshake ACK).

---

## 4. Service Version Detection
**Purpose:** Interrogate open ports to determine the exact application software and version numbers.

```bash
nmap -sT -sV --version-intensity 5 -p 21,22,23,53,80,139,443,445,3306,8080 -oN Service_Version_Results.txt <TARGET_IP>
```
**Expected Output:** `VERSION` column populated with daemon banners (e.g., `OpenSSH 8.9p1`, `Apache httpd 2.4.52`, `vsftpd 2.3.4`).

---

## 5. Operating System Detection
**Purpose:** Fingerprint the target's TCP/IP stack to estimate the OS family and kernel/build version.

```bash
nmap -O --osscan-guess -oN OS_Detection_Results.txt <TARGET_IP>
```
**Expected Output:** `OS details`, `Running`, `OS CPE`, and `Aggressive OS guesses` with confidence percentages.

---

## 6. Combined Safe Lab Audit Command
**Purpose:** Execute a single, non-destructive reconnaissance pass suitable for documentation.

```bash
nmap -sT -sV -O -T3 --reason -oA lab_recon_<TARGET_IP> <TARGET_IP>
```
*Note: Do not use `-T5`, `--script dos`, or intrusive brute-force scripts in this audit.*
