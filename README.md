**Author:** Anuj Kumar | [LinkedIn](https://linkedin.com/in/anuj-kumar-p) | [TryHackMe](https://tryhackme.com/p/AgreeableAK)

# 🛡️ Wazuh SOC Home Lab: SIEM, XDR, Detection Engineering & Automated Incident Response with Wazuh

[![SIEM](https://img.shields.io/badge/SIEM%20%26%20XDR-Wazuh%204.14.10-0055FF?style=for-the-badge&logo=wazuh&logoColor=white)](https://wazuh.com/)
[![Telemetry](https://img.shields.io/badge/Telemetry-Sysmon%20%7C%20EventLog%20%7C%20Syslog-2EA44F?style=for-the-badge)]()
[![SOAR](https://img.shields.io/badge/Containment-Wazuh%20Active%20Response-D93F0B?style=for-the-badge)]()
[![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-8A2BE2?style=for-the-badge)]()


> This repository documents an end-to-end **Security Operations Center (SOC)** engineering and threat-hunting lab built from scratch using **Wazuh**, **Sysmon**, **Ubuntu Linux**, and **Windows**. Across **8 structured phases (Phases 0–7)**, I architected a centralized SIEM/XDR pipeline, onboarded multi-OS endpoints, engineered custom XML detection rules, implemented real-time File Integrity Monitoring (FIM), automated SSH brute-force containment via Active Response (`iptables`), and conducted a full multi-host incident investigation mapped to MITRE ATT&CK.

TL;DR - A home SOC lab built to learn how a SIEM/XDR platform collects endpoint telemetry, raises detections, and supports an investigation.

> Built following MYDFIR's *Wazuh SOC Analyst Challenge*. Everything here is my own run-through, with my own screenshots, configs, and troubleshooting notes.
---

## 👤 Analyst Profile & Project Metadata

| Field | Details |
| :--- | :--- |
| **Security Analyst** | `Anuj Kumar` |
| **Target Role** | SOC Analyst L1 • Detection & Incident Response Engineer |
| **LinkedIn** | https://linkedin.com/in/anuj-kumar-p |
| **Lab Environment** | • VMware Workstation Pro • Ubuntu Server • Windows 11 Pro |
| **Lab Reference** | Built following the **MyDFIR Wazuh SOC Analyst Challenge** |

---

##  Lab Architecture

![Home Lab Architecture](./screenshots/Wazuh-SIEM-SOC-Home-Lab-Architecture.png)

**End-to-End SOC Dashboard & Active Agents**  
![Wazuh SOC Lab Hero Overview](./screenshots/04_full_soc_dashboard.png)

---

##  Key SOC Skills Demonstrated

* **SIEM & Log Pipeline Engineering:** Deployed Wazuh Manager, Indexer, Filebeat, and Dashboard; enabled full raw telemetry indexing (`wazuh-archives-*`) for deep forensic threat hunting.
* **Endpoint Telemetry & Instrumentation:** Onboarded Windows and Ubuntu agents and configured **Sysmon** (Windows & Linux) to capture granular process creation (`Event ID 1`), parent-child trees, and command-line arguments.
* **Threat Hunting & Log Correlation:** Investigated Windows Security Event IDs (`4624`, `4625`, `4720`, `4722`, `4726`, `4732`), SIDs/RIDs, Logon Types, and correlated Linux `sshd` PIDs with Sysmon process trees.
* **SOC Visualization:** Designed a multi-panel analyst dashboard tracking failed Windows logons (Metric), authentication spikes (Line Chart), and SSH brute-force sources (Data Table).
* **Detection Engineering & FIM:** Configured real-time File Integrity Monitoring (`syscheck`) on sensitive directories and authored custom XML detection rules in `local_rules.xml`.
* **Automated Containment (SOAR):** Configured Wazuh **Active Response** (`firewall-drop`) to dynamically block brute-forcing IPs at the Linux host firewall (`iptables`).

---

##  Project Documentation Index & Phase Breakdown


---

### [Phase 0: Wazuh SIEM & XDR Architecture Study](./00_wazuh_architecture_and_foundation.md)
* **Focus:** Architectural blueprint of Wazuh Agents, Server, Indexer, and Dashboard, communication ports, compliance frameworks (`PCI-DSS`, `HIPAA`, `NIST`, `GDPR`), and core modules.
* **📄 Full Documentation:** [`00_wazuh_architecture_and_foundation.md`](./00_wazuh_architecture_and_foundation.md)

> **Wazuh Data Flow Diagram**  
> ![Phase 0 Architecture Diagram](./screenshots/00_architecture_diagram_Topology_Dataflow.png)

---

### [Phase 1: Wazuh Server Deployment & Telemetry Archiving](./01_wazuh_server_deployment.md)
* **Focus:** Provisioning the Ubuntu `wazuh-server` VM, running the all-in-one Wazuh installer, enabling `logall_json` in `ossec.conf` and `archives` in `filebeat.yml`, building the `wazuh-archives-*` index pattern, and snapshotting the baseline.
* **📄 Full Documentation:** [`01_wazuh_server_deployment.md`](./01_wazuh_server_deployment.md)

> **[Wazuh Dashboard & `wazuh-archives-*` Index]**  
> * **Wazuh Overview Dashboard:** ![Wazuh Web Dashboard logged in over HTTPS](./screenshots/01_wazuh_web_overview_dashboard.png)

> * **Wazuh Discover `wazuh-archives-*` Index:** ![Wazuh Discover interface showing the wazuh-archives index](./screenshots/01_wazuh_archives_index.png)

---

### [Phase 2: Endpoint Agent Enrollment & Sysmon Telemetry](./02_endpoint_agents_and_sysmon.md)
* **Focus:** Deploying Wazuh agents on Windows and Ubuntu Linux endpoints, installing **Sysmon** (with XML configurations) on both OSes, and ingesting `Microsoft-Windows-Sysmon/Operational` and Linux `syslog` telemetry.
* **📄 Full Documentation:** [`02_endpoint_agents_and_sysmon.md`](./02_endpoint_agents_and_sysmon.md)

> **Active Windows & Linux Agents in Wazuh**  
![Phase 2 Active Agents](./screenshots/02_active_agents_dashboard.png)

---

### [Phase 3: Adversary Simulation, Telemetry Generation & Threat Hunting](./03_telemetry_generation_and_log_analysis.md)
* **Focus:** Simulating Windows discovery (`whoami`, `ipconfig /all`, `net user`) and rogue admin account creation/deletion (`student1`), launching SSH brute-force and lateral movement from Windows to Linux (`/tmp/loot.txt`), and correlating SSH sessions with Sysmon process events.
* **📄 Full Documentation:** [`03_telemetry_generation_and_log_analysis.md`](./03_telemetry_generation_and_log_analysis.md)

> **Correlated Windows/Linux Attack Telemetry in Discover**   
> ![Phase 3 Threat Hunting Logs](./screenshots/03_win_account_events.png)

---

### [Phase 4: Custom SOC Dashboard & Telemetry Visualizations](./04_soc_dashboard_and_visualizations.md)
* **Focus:** Engineering a custom three-panel SOC analyst dashboard (`AgreeableAK - Basic SOC Activity Overview`) featuring a **Metric** counter for failed Windows logons (`4625`), a **Line Chart** for authentication activity spikes, and a **Data Table** breaking down SSH brute-force sources.
* **📄 Full Documentation:** [`04_soc_dashboard_and_visualizations.md`](./04_soc_dashboard_and_visualizations.md)

> **Complete Custom SOC Dashboard**  
![Phase 4 Custom SOC Dashboard](./screenshots/04_full_soc_dashboard.png)

---
### [Phase 5: File Integrity Monitoring (FIM) & Custom Detection Rules](./05_fim_and_custom_detection_rules.md)
* **Focus:** Configuring real-time `syscheck` FIM on Windows (`C:\company-data`) and Linux (`/opt/company-data`) to capture file hashes on change, and writing a custom XML rule in `local_rules.xml` to trigger a high-severity alert whenever the Windows `Guest` account (`Event ID 4722`) is enabled.
* **📄 Full Documentation:** [`05_fim_and_custom_detection_rules.md`](./05_fim_and_custom_detection_rules.md)

> **Custom Detection Rule Alert Triggered**  
![Phase 5 Custom Detection Rule Alert](./screenshots/05_custom_rule_triggered.png)

---

### [Phase 6: Automated Incident Containment via Active Response](./06_active_response_ssh_containment.md)
* **Focus:** Enabling Wazuh **Active Response** (`firewall-drop`) on the manager for SSH brute-force custom alert (`Rule 100101`) and validating that the Linux agent automatically inserts an `iptables` `DROP` rule blocking the attacking Windows host in real time.
* **📄 Full Documentation:** [`06_active_response_ssh_containment.md`](./06_active_response_ssh_containment.md)

> **Automated `iptables` Block & Attacker Timeout Proof**  
![Phase 6 Active Response Containment](./screenshots/06_iptables_drop_proof.png)

---

### [Phase 7: End-to-End SOC Incident Investigation Report](./07_end_to_end_soc_investigation_report.md)
* **Focus:** Formal Tier 1/2 SOC Incident Investigation Report reconstructing the complete multi-host intrusion timeline, MITRE ATT&CK technique mappings, Indicators of Compromise (IOCs), containment actions, and hardening recommendations.
* **📄 Full Documentation:** [`07_end_to_end_soc_investigation_report.md`](./07_end_to_end_soc_investigation_report.md)

> **End-to-End Investigation Evidence & Timeline**  
> * Screenshot highlighting multi-host alert triage/final investigation deliverable summary.  
> ![Phase 7 Incident Investigation Report](./screenshots/07_final_report_proof.png)

---

## 📁 Repository Structure

```text
wazuh-soc-lab/
├── README.md                                        # Project overview (this file)
├── 00_wazuh_architecture_and_foundation.md          # Phase 0: Wazuh SIEM/XDR architecture & core concepts
├── 01_wazuh_server_deployment.md                    # Phase 1: Server installation, Filebeat & archive indexing
├── 02_endpoint_agents_and_sysmon.md                 # Phase 2: Windows/Linux agent onboarding & Sysmon setup
├── 03_telemetry_generation_and_log_analysis.md      # Phase 3: Adversary simulation & cross-log threat hunting
├── 04_soc_dashboard_and_visualizations.md           # Phase 4: Custom SOC dashboard panels & KQL visualizations
├── 05_fim_and_custom_detection_rules.md             # Phase 5: Real-time FIM & custom XML detection rules
├── 06_active_response_ssh_containment.md            # Phase 6: Automated SSH brute-force blocking (firewall-drop)
├── 07_end_to_end_soc_investigation_report.md        # Phase 7: Formal SOC incident investigation & IOC report
├── screenshots/                                     # Folder storing all labeled screenshot proofs
└── configs/        ossec.conf snippets, Sysmon config, custom rules
```

## Credits

- [MYDFIR](https://www.youtube.com/@MyDFIR) for the Wazuh SOC Analyst Challenge walkthrough
- [Wazuh documentation](https://documentation.wazuh.com/)