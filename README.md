# Network Scanning and Host Enumeration with Nmap

## Project Overview

This project documents a network scanning and host enumeration lab performed in an isolated VirtualBox cybersecurity environment. The goal of the lab was to use Nmap to discover active hosts, identify open ports, enumerate services and versions, detect operating system details, analyze port states, scan UDP services, and perform a lightweight vulnerability scan.

The target system was Metasploitable 2, an intentionally vulnerable virtual machine used for authorized security training.

## Lab Environment

- Scanner: Kali Linux
- Target: Metasploitable 2
- Firewall/Router: pfSense
- Tool Used: Nmap
- Environment: Isolated VirtualBox lab network

## Skills Demonstrated

- Network discovery
- Host enumeration
- TCP port scanning
- UDP scanning
- Service and version detection
- Operating system detection
- Port state analysis
- Vulnerability scanning with Nmap scripts
- Security documentation and reporting

  ## Key Findings

### Host Discovery

The host-discovery scan identified two active systems:

| IP Address | System |
|---|---|
| 192.168.2.1 | pfSense firewall/router interface |
| 192.168.2.200 | Metasploitable 2 vulnerable target |

### Operating System Detection

Nmap identified the target as a general-purpose system running Linux 2.6.x. The target was approximately two network hops away from the Kali Linux scanning machine.

### Exposed Services

The target exposed numerous remote-access, database, file-sharing, and web services:

| Port | Service | Version or Significance |
|---|---|---|
| 21/tcp | FTP | Unencrypted legacy file-transfer service |
| 23/tcp | Telnet | Unencrypted remote-access service |
| 53/tcp | DNS | ISC BIND 9.4.2 |
| 80/tcp | HTTP | Apache HTTP Server 2.2.8 |
| 139/445 | NetBIOS/SMB | Network file-sharing services |
| 1524/tcp | Bindshell | Metasploitable root-shell service |
| 3306/tcp | MySQL | Exposed database service |
| 5432/tcp | PostgreSQL | Exposed database service |
| 5900/tcp | VNC | Remote desktop service |
| 6667/tcp | IRC | UnrealIRCd service |
| 8180/tcp | HTTP | Apache Tomcat/Coyote JSP engine |

### Vulnerability Scan Results

| Finding | Evidence | Risk |
|---|---|---|
| Metasploitable root shell | Port 1524/tcp exposed a bindshell/root-shell service | Critical |
| Suspected UnrealIRCd backdoor | Port 6667/tcp appeared to run a trojaned UnrealIRCd version | High |
| Exposed legacy services | FTP, Telnet, rlogin, and rexec were accessible | High |
| Exposed database services | MySQL and PostgreSQL were reachable from the scanning network | Medium |
| Weak Diffie-Hellman configuration | The NSE scan reported weak shared groups that could permit passive eavesdropping | Medium |

## Security Impact

The target presented a large attack surface because numerous outdated and unnecessary services were accessible. The exposed root shell and suspected UnrealIRCd backdoor represented the most serious findings because they could potentially provide unauthorized command execution. Cleartext services such as FTP and Telnet also increased the risk of credential interception.

## Recommended Remediation

- Remove unauthorized bindshells and backdoor services.
- Disable services that are not operationally required.
- Replace FTP and Telnet with encrypted alternatives such as SFTP and SSH.
- Restrict database and administrative ports with firewall rules.
- Patch or upgrade outdated software.
- Limit SMB access to trusted systems.
- Apply network segmentation and least-privilege access.
- Rescan the target after remediation.

## Commands Used

```bash
nmap --version
ip -br addr
nmap -sn 192.168.2.0/24
nmap -sV -oN scan_results.txt 192.168.2.200
sudo nmap -O -oN task1_os_detection.txt 192.168.2.200
sudo nmap -sS -oN task2_syn_scan.txt 192.168.2.200
sudo nmap -sU -oN task3_udp_scan.txt 192.168.2.200
nmap --reason -oN task4_reasons.txt 192.168.2.200
sudo nmap --script vuln -oN task5_vuln_scan.txt 192.168.2.200
