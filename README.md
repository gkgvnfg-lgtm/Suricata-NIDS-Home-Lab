# 🛡️ Network Intrusion Detection System (NIDS) Home Lab with Suricata & Nmap

## 📌 Project Overview
This project demonstrates the deployment, configuration, and testing of an open-source **Network Intrusion Detection System (NIDS)** using **Suricata** on an Ubuntu Virtual Machine. To validate the detection capabilities of the NIDS, various reconnaissance, stealth scanning, and enumeration attacks were simulated from a Windows Host machine using **Nmap / Zenmap** over an isolated VirtualBox network.

The goal of this lab is to understand network traffic monitoring, signature-based intrusion detection, rule management, and SOC alert log analysis.

---

## 🏗️ Lab Architecture & Tools Used
* **Hypervisor:** Oracle VirtualBox
* **Defender / Target VM:** Ubuntu Desktop (IP: `192.168.56.101`)
* **NIDS Engine:** Suricata (`v8.0.9`) with Emerging Threats Open Ruleset
* **Attacker Machine:** Windows Host OS (IP: `192.168.56.1`)
* **Attack / Scanning Tool:** Nmap & Zenmap GUI (`v7.99`)
* **Network Configuration:** Dual-Adapter Setup (**Host-Only Adapter** for isolated attack simulation + **NAT** for internet access)

---

## ⚙️ Installation & Configuration Steps

### 1. Install Suricata & Update Rules (Ubuntu VM)
Installed Suricata and fetched the latest Emerging Threats signatures using `suricata-update`:
```bash
sudo apt update && sudo apt install suricata -y
sudo suricata-update
```

### 2. Configure `suricata.yaml`
Edited `/etc/suricata/suricata.yaml` to define the home network and capture interface:
```yaml
vars:
  address-groups:
    HOME_NET: ""
    EXTERNAL_NET: "!$HOME_NET"

af-packet:
  - interface: enp0s3

default-rule-path: /var/lib/suricata/rules
rule-files:
  - suricata.rules
```

### 3. Validate Configuration & Start Service
Tested the YAML syntax and started the Suricata daemon:
```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl enable --now suricata
sudo systemctl status suricata
```

### 4. Monitor Live Alerts
Monitored real-time intrusion alerts via `fast.log`:
```bash
sudo tail -f /var/log/suricata/fast.log
```

---

## 🎯 Attack Simulations & Detection Results

The following scans and attack simulations were executed from the Windows Host (`192.168.56.1`) against the Ubuntu NIDS (`192.168.56.101`):

| Attack / Scan Type | Nmap Command Executed | Suricata Detection & Alert Generated |
| :--- | :--- | :--- |
| **TCP SYN Stealth Scan** | `nmap -sS 192.168.56.101` | Detected abnormal TCP SYN probes and port scanning behavior. |
| **Xmas Tree Scan** | `nmap -sX 192.168.56.101` | Triggered `ET SCAN Nmap XMAS Tree Scan` (FIN, PSH, URG flags set). |
| **Aggressive Scan** | `nmap -T4 -A -v 192.168.56.101` | Generated multiple alerts for OS fingerprinting, NSE scripts, and service enumeration. |
| **SSH Brute-Force Test** | `nmap -p 22 --script ssh-brute 192.168.56.101` | Detected repeated authentication attempts on Port 22 (`ET SCAN Potential SSH Scan`). |
| **ICMP / Protocol Anomalies** | `nmap -sn 192.168.56.101` | Logged `SURICATA ICMPv4 unknown code` and `TCP wscale over maximum` alerts. |

---

## 📊 Alert Log Analysis (`fast.log`)

Below is a sample alert captured in `/var/log/suricata/fast.log` during the Nmap scan:

```log
12/29/2026-11:38:56.164825  [**] [1:2200075:2] SURICATA IPv4 unknown code [**] [Classification: Generic Protocol Command Decode] [Priority: 3] {ICMP} 192.168.56.1 -> 192.168.56.101
```

### 🔍 Breakdown of the Alert:
* **Timestamp (`12/29/2026-11:38:56`):** Exact date and time the suspicious packet was intercepted.
* **Signature ID (`[1:2200075:2]`):** Unique Suricata rule SID that matched the traffic pattern.
* **Alert Description (`SURICATA IPv4 unknown code`):** Identifies the specific protocol anomaly or scan signature.
* **Priority (`Priority: 3`):** Severity level assigned by the classification ruleset.
* **Traffic Flow (`{ICMP} 192.168.56.1 -> 192.168.56.101`):** Confirms traffic originating from the attacker machine (`192.168.56.1`) targeting the monitored Ubuntu server (`192.168.56.101`).


---

## 📂 Repository Structure
```text
Suricata-NIDS-Home-Lab/
├── README.md                  # Project documentation and alert analysis
├── configs/
│   └── suricata.yaml          # Configured Suricata YAML file
├── logs/
│   └── sample-fast.log        # Captured live alerts from fast.log
└── screenshots/
    ├── 01-live-alerts-detection.png
    └── 02-suricata-status.png
```

---

## ⚠️ Disclaimer
This project was created strictly for educational purposes and cybersecurity skill development inside an isolated virtual lab environment.
