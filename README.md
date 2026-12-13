# Project Name: Red Teaming Architecture Demo

> **⚠️ ACADEMIC & EDUCATIONAL PURPOSE ONLY**  
> This project was developed strictly for academic coursework, controlled laboratory demonstrations, and authorized red teaming research. It is intended solely to help students, defenders, and researchers understand network protocols, process execution mechanics, and telemetry generation.

---

## ⚖️ Legal Disclaimer

This software is provided for educational and authorized testing purposes only. 

* **Authorized Environments Only:** This tool must only be executed in isolated laboratory virtual machines (VMs) or networks where you have explicit, written authorization from the system owner.
* **Prohibited Use:** Any unauthorized execution, deployment, or targeting against systems or networks without prior mutual consent is strictly illegal and violates computer crime laws (such as the US Computer Fraud and Abuse Act - CFAA).
* **Liability:** The author(s) assume no liability and are not responsible for any misuse, damage, or illegal activity caused by the use or modification of this code. By using this repository, you agree to take full responsibility for your actions.

---

## 🎯 Lab Objectives & Scope

This project demonstrates the core architectural components of client-operator communication:
* **Protocol & Socket Design:** Exploring basic TCP socket persistence and connection management.
* **Defense & Detection Telemetry:** Providing a benign baseline to test host-based (EDR/SIEM) process spawning rules and network inspection tools.
* **Intended Deployment:** Run strictly within isolated host-only or NAT network segments (e.g., VirtualBox, VMware, Proxmox lab VLANs).


## 🛡️ Detection notes (blue-team view)

This lab exists so defenders can practice spotting basic command-and-control behaviour. Based on what the code in this repo actually does:

**Behaviour**

- `client.py` makes an outbound TCP connection to a hardcoded lab handler (`10.13.37.5:443`) and, if it drops, retries every 10 seconds.
- The traffic is plain TCP on port 443 with **no TLS**, so it is not real HTTPS.
- Each received string is run with `subprocess.run(cmd, shell=True)` and the output is sent back.
- `handler.py` listens on `0.0.0.0:443` and relays operator commands to connected sessions.

**Telemetry it produces**

| Source | What to look for |
| --- | --- |
| Process creation (Sysmon Event ID 1, Windows Security 4688, Linux auditd `execve`) | A `python` process spawning `cmd.exe`/`powershell.exe` (Windows) or `sh`/`bash` (Linux) repeatedly, with the command line coming from the network |
| Network connections (Sysmon Event ID 3, firewall or flow logs) | A script interpreter making outbound connections to the same internal IP on 443, reconnecting at a steady ~10 second interval |
| Network traffic (Zeek, Suricata) | Traffic on port 443 that is not a TLS handshake (for example Zeek `conn.log` showing `service` other than `ssl`) |

**Detection ideas to try**

These are ideas to build and test in your own SIEM lab. They are not yet implemented as rules in this repository.

1. Alert when a scripting interpreter is the parent of a command shell **and** has an active outbound connection.
2. Flag fixed-interval reconnects from one host to one destination (beacon-style periodicity).
3. Flag non-TLS protocol traffic on port 443.

A natural next step for this project is a `detections/` folder with tested Sigma or Wazuh rules for the three ideas above, plus the log samples they fired on.
