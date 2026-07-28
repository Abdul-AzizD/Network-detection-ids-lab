# Network Intrusion Detection System (IDS) Lab

## Project Overview
This project demonstrates the design, deployment, and validation of a host-based Network Intrusion Detection System (IDS) using **Suricata** on an Ubuntu server. 
The goal of this lab was to establish network control, author custom detection signatures, and successfully capture real-time telemetry from stealth scanning activity (Nmap).

## Infrastructure & Tech Stack
* **Target Node:** Ubuntu Server (Headless, managed via SSH)
* **Attacker Node:** Windows / Kali Host
* **IDS Engine:** Suricata v8.0.3
* **Firewall:** UFW (Uncomplicated Firewall)
* **Reconnaissance Tool:** Nmap

---

## Key Implementations

### 1. Server Hardening & Network Control
* Configured power management policies (`HandleLidSwitch=ignore`) for headless operations on physical server hardware.
* Enforced host-based firewall rules (`ufw default deny incoming`) to transition target open ports to a `filtered` state, reducing external attack surfaces.

### 2. Custom IDS Rule Engineering
Authored a custom detection signature inside `/etc/suricata/rules/local.rules` to target stealth TCP SYN scans by matching specific packet flags (`flags:S`).

```suricata
alert tcp any any -> any any (msg:"NMAP SYN SCAN DETECTED"; flags:S; sid:1000001; rev:1;)