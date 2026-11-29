# Project Documentation: Endpoint Agent Enrollment & Sysmon Integration (Phase 2)

> **Document Purpose:** Technical documentation detailing the onboarding of Windows 11 Pro and Ubuntu 24.04.5 LTS endpoints into Wazuh `4.14.10` and deploying Sysmon on both platforms for granular host-level visibility.

---

## 1. Project & Endpoint Inventory Metadata

| Parameter | Windows Endpoint | Linux Endpoint |
| :--- | :--- | :--- |
| **Analyst Name** | `Anuj Kumar` | `Anuj Kumar` |
| **Hostname / Agent Name** | `DESKTOP-VP4SBK2 / Alice-Win` | `ubuntu-linux / Bob-Linux` |
| **Local User Account** | `Alice` | `bob` |
| **Operating System** | `Windows 11 Pro, Version 26H2 (Build 26300.10075)` | `Ubuntu 24.04.5 LTS (Kernel 6.8.0-149-generic)` |
| **IP Address** | `192.168.99.128` | `192.168.99.129` |
| **Allocated Resources** | `2 vCPU, 5 GB RAM, 64 GB Disk (NAT)` | `2 vCPU, 4 GB RAM, 30 GB SCSI Disk (NAT)` |
| **Wazuh Agent Version** | `4.14.10` | `4.14.10` |
| **Wazuh Agent ID** | `[001]` | `[002]` |
| **Sysmon Config Used** | `sysmonconfig.xml` (Olaf Hartong) | `collect-all.xml` (Sysmon for Linux) |
| **Snapshot Name** | `win11-sysmon-ready` | `ubuntu-sysmon-ready` |

---

## 2. Summary
Standard operating system logs often lack the granularity required to detect sophisticated post-exploitation techniques (such as process injection, parent-child process anomalies, and network socket creation). In Phase 2, two endpoint VMs—**Windows 11 Pro** (`DESKTOP-VP4SBK2`, `192.168.99.128`) and **Ubuntu 24.04.5 LTS** (`ubuntu-linux`, `192.168.99.129`)—were provisioned, enrolled as **Wazuh 4.14.10** agents reporting to `192.168.99.130`, and instrumented with **Sysmon (System Monitor)**. Custom ingestion channels were configured so that high-fidelity Sysmon events flow directly into the Wazuh Indexer.

---

## 3. Implementation Methodology

### 3.1 Windows 11 Endpoint (`DESKTOP-VP4SBK2`) & Sysmon Deployment
1. **Endpoint Preparation:**
   * Provisioned `DESKTOP-VP4SBK2` (`Windows 11 Pro 26H2`, `2 vCPU`, `5 GB RAM`, `64 GB Disk`, IP `192.168.99.128`) and enabled **Remote Desktop Protocol (RDP)** to streamline administrative operations and simulate remote access scenarios.
2. **Wazuh 4.14.10 Agent Enrollment:**
   * Generated the PowerShell deployment command via **Wazuh Dashboard > Agents > Deploy new agent** pointing to manager IP `192.168.99.130`.
   * Executed the installer via elevated PowerShell and started the service:
     ```powershell
     NET START WazuhSvc
     ```
3. **Sysmon Installation:**
   * Downloaded **Sysinternals Sysmon** alongside a community-vetted XML configuration (`sysmonconfig.xml`).
   * Installed Sysmon as a system driver/service:
     ```powershell
     .\Sysmon64.exe -accepteula -i sysmonconfig.xml
     ```
4. **Forwarding Sysmon Logs to Wazuh:**
   * Edited `C:\Program Files (x86)\ossec-agent\ossec.conf` to monitor the Sysmon Operational Windows Event Channel:
     ```xml
     <localfile>
       <location>Microsoft-Windows-Sysmon/Operational</location>
       <log_format>eventchannel</log_format>
     </localfile>
     ```
   * Restarted `WazuhSvc` to apply configuration changes.


> * **Windows Sysmon Installation & `ossec.conf` Channel Config:** ![Windows Sysmon Setup](./screenshots/02_windows_sysmon_setup.png)

---

### 3.2 Linux Endpoint (`ubuntu-linux`) & Sysmon for Linux Deployment
1. **Wazuh 4.14.10 Agent Enrollment:**
   * Generated the Debian/Ubuntu deployment command from the Wazuh Dashboard (`WAZUH_MANAGER="192.168.99.130"` and `WAZUH_AGENT_NAME="Bob-Linux"`).
   * Installed the `.deb` package, reloaded systemd daemon, and enabled the `wazuh-agent` service:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl enable wazuh-agent
     sudo systemctl start wazuh-agent
     ```
2. **Sysmon for Linux Installation:**
   * Registered the Microsoft package repository key and installed `sysmonforlinux` on Ubuntu `24.04.5 LTS`:
     ```bash
     sudo apt-get update && sudo apt-get install -y sysmonforlinux
     ```
   * Applied the XML telemetry collection configuration (`collect-all.xml`):
     ```bash
     sudo sysmon -accepteula -i collect-all.xml
     ```
3. **Telemetry Verification:**
   * Confirmed Sysmon events were written to `/var/log/syslog` and automatically ingested by the Wazuh agent's default syslog collector (`<location>/var/log/syslog</location>`).
   * Executed test commands (e.g., `uname -a`) on `ubuntu-linux` (`192.168.99.129`) and verified **Sysmon Event ID 1 (Process Create)** appeared in Wazuh **Discover** filtered by `agent.name: "ubuntu-linux"`.


> * **Linux Sysmon Installation & `/var/log/syslog` Verification:** ![Linux Sysmon Setup](./screenshots/02_linux_sysmon_setup.png)

---

## 4. End-to-End Agent & Telemetry Proof

> * **Wazuh Dashboard Active Agents Overview:** ![Wazuh Active Agents](./screenshots/02_active_agents_dashboard.png)

> * **Linux Sysmon Logs in Wazuh Discover (`wazuh-archives-*`):** ![Linux Sysmon Logs in Discover](./screenshots/02_sysmon_discover_logs_linux.png)
> * **Windows Sysmon Logs in Wazuh Discover (`wazuh-archives-*`):** ![Windows Sysmon Logs in Discover](./screenshots/02_sysmon_discover_logs_windows.png)
---

## 5. Telemetry Verification Matrix

| Endpoint | Telemetry Source | Verification Action | Field / Filter Used in Wazuh | Status |
| :--- | :--- | :--- | :--- | :--- |
| `DESKTOP-VP4SBK2` (`192.168.99.128`) | Wazuh Agent `4.14.10` Heartbeat | Checked agent status in Dashboard | `agent.status: active` | `Verified` |
| `DESKTOP-VP4SBK2` (`192.168.99.128`) | Sysmon Operational Log | Launched `cmd.exe` / `powershell.exe` | `agent.name: "Alice-Win"` & `data.win.system.channel: "Microsoft-Windows-Sysmon/Operational"` | `Verified` |
| `ubuntu-linux` (`192.168.99.129`) | Wazuh Agent `4.14.10` Heartbeat | Checked agent status in Dashboard | `agent.status: active` | `Verified` |
| `ubuntu-linux` (`192.168.99.129`) | Sysmon for Linux (`syslog`) | Executed `uname` command | `agent.name: "Bob-Linux"` & `syslog` process creation fields | `Verified` |

---
