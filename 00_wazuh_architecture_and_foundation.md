# Project Documentation: Wazuh SIEM & XDR Architecture Study (Phase 0)

> **Document Purpose:** Technical foundation and architectural blueprint for building an Security Operations Center (SOC) home lab using Wazuh.

---

## 1. Project & Analyst Metadata


| Field | Details |
| :--- | :--- |
| **Analyst Name** | `Anuj Kumar` |
| **Role / Target Title** | SOC Analyst (Tier 1 / Fresher) |
| **Reference Material** | MyDFIR — *Wazuh 101: What is Wazuh?* |
| **Wazuh Version Studied** | `Wazuh v4.14.10` |

---

## 2. Summary
This document outlines the foundational architecture, operational workflows, and security capabilities of **Wazuh**, an open-source Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) platform. Understanding this architecture is the critical prerequisite for deploying, configuring, and conducting threat hunting within a functional SOC environment.

### Key Objectives
1. Understand the four core components of the Wazuh stack and their data-flow relationships.
2. Map Wazuh capabilities to standard SOC operations (Log Management, Threat Detection, Incident Response, and Compliance).
3. Identify supported endpoint platforms, cloud integrations, and third-party security toolchains.

---

## 3. Core Platform Architecture

Wazuh operates on a distributed, scalable client-server model divided into four primary components:

```
+-----------------------+       Encrypted Channel       +-----------------------+
|   Endpoint / Cloud    | ----------------------------> |     Wazuh Server      |
|    (Wazuh Agent)      |      (TCP/UDP 1514/1515)      |  (Manager & Analysis) |
+-----------------------+                               +-----------------------+
                                                                    |
                                                                    | Filebeat / JSON
                                                                    v
+-----------------------+       HTTPS / REST API        +-----------------------+
|    Wazuh Dashboard    | <---------------------------- |     Wazuh Indexer     |
|  (Web UI / Kibana)    |                               |  (OpenSearch Engine)  |
+-----------------------+                               +-----------------------+
```


### 3.1 Wazuh Agent
* **Role:** Lightweight telemetry collector installed on monitored endpoints (Windows, Linux, macOS, Solaris, AIX).
* **Functions:**
  * Collects OS-level event logs, syslog, and application logs.
  * Monitors file system modifications in real time via File Integrity Monitoring (FIM).
  * Scans for rootkits, malware anomalies, and policy/configuration drift.
  * Executes automated remediation scripts triggered by the Wazuh Server.
* **Agentless Monitoring:** Network devices (firewalls, switches, routers) that cannot run an agent forward logs directly to the Wazuh Server via standard **Syslog**.

### 3.2 Wazuh Server (Manager)
* **Role:** The central intelligence engine responsible for ingesting, parsing, analyzing, and correlating incoming telemetry.
* **Core Processing Pipeline:**
  1. **Decoding:** Extracts structured fields (e.g., source IP, username, event ID) from raw unstructured logs using XML decoders.
  2. **Rule Matching:** Evaluates decoded fields against a hierarchical ruleset (assigned severity levels `0` to `15`).
  3. **Threat Intelligence Enrichment:** Cross-references indicators of compromise (IOCs) against threat feeds and CDB lists.
  4. **Agent Administration:** Manages agent registration, authentication keys, centralized configuration (`agent.conf`), and remote upgrades.

### 3.3 Wazuh Indexer
* **Role:** High-performance, distributed search and analytics engine (built on OpenSearch).
* **Functions:**
  * Indexes and stores JSON-formatted alerts (`wazuh-alerts-*`) and raw archived logs (`wazuh-archives-*`).
  * Enables sub-second full-text querying, field aggregation, and long-term historical retention for threat hunting and compliance audits.

### 3.4 Wazuh Dashboard
* **Role:** Web-based graphical user interface (built on OpenSearch Dashboards) used by SOC analysts.
* **Key Modules:**
  * **Security Events & Threat Hunting:** Querying, filtering, and visualizing telemetry.
  * **Integrity Monitoring:** Tracking unauthorized changes to critical files and Windows Registry keys.
  * **Vulnerability Detection:** Correlating endpoint software inventories against CVE databases.
  * **Regulatory Compliance:** Pre-built dashboards mapping alerts to **PCI-DSS, GDPR, HIPAA, NIST 800-53, and TSC**.

---

## 4. Key SOC Capabilities & Integrations

| Capability | Operational Description | SOC Use Case |
| :--- | :--- | :--- |
| **File Integrity Monitoring (FIM)** | Tracks creation, modification, permission changes, and deletion of files/registry keys along with cryptographic hashes (`MD5`, `SHA1`, `SHA256`). | Detecting web shells, ransomware encryption activity, or tampering with `/etc/passwd` and Windows System32 binaries. |
| **Security Configuration Assessment (SCA)** | Scans endpoints against hardened baselines (e.g., CIS Benchmarks). | Identifying weak password policies, open insecure ports, or disabled host firewalls. |
| **Active Response** | Executes automated countermeasures on endpoints when specific high-severity rules trigger. | Blocking a brute-forcing IP via `iptables`/`netsh` or disabling a compromised user account. |
| **Cloud & Container Monitoring** | Native API integrations for **AWS, Microsoft Azure, Google Cloud (GCP), Office 365, and GitHub**, plus Docker/Kubernetes runtime monitoring. | Monitoring AWS CloudTrail logs, IAM privilege escalations, or unauthorized container launches. |
| **Third-Party Ecosystem** | Integrates with **VirusTotal, YARA, Suricata (IDS/IPS), Splunk, and Elastic Stack**. | Automatically scanning newly dropped files via VirusTotal API or correlating Suricata network alerts with host process logs. |

---

## 5. Host Readiness & Lab Pre-Flight Verification

### Host Machine Specifications (Custom Entry)
* **Host OS:** `Windows 11 Home`
* **CPU / RAM Available:** `8 Cores / 24 GB RAM`
* **Allocated Lab Storage:** `200 GB SSD`

> **Host System Specifications & ISO Downloads**  
>![Host System Specifications](./screenshots/Host-System-Info.png)
>![Host Readiness and ISOs](./screenshots/iso-Windows-Ubuntu.png)

