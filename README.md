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
