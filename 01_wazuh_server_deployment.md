# Project Documentation: Wazuh Server Deployment & Telemetry Archiving (Phase 1)

> **Document Purpose:** Step-by-step technical implementation guide documenting the deployment of the core Wazuh `4.14.10` SIEM server, hypervisor networking, and full-telemetry archive logging.

---

## 1. Project & Lab Environment Metadata

| Field | Details |
| :--- | :--- |
| **Analyst Name** | `Anuj Kumar` |
| **Project Phase** | Phase 1 — Infrastructure & SIEM Server Deployment |
| **Hypervisor Used** | `VMware Workstation Pro 26H1` |
| **VM Hostname & User** | `wazuh` (Admin user: `wazuh-admin`) |
| **Operating System & Kernel** | `Ubuntu 24.04.5 LTS` (`Linux 6.8.0-149-generic`, `x86-64`) |
| **Allocated Resources** | `4 vCPU, 8 GB RAM, 100 GB SCSI Hard Disk` |
| **Server IP Address** | `192.168.99.130` |
| **Network Adapter Mode** | `NAT` (`192.168.99.0/24` subnet) |
| **Wazuh Stack Version** | `Wazuh 4.14.10` (All-in-One) |
| **Baseline Snapshot Name** | `wazuh configured` |

---

## 2. Summary
In Phase 1, a dedicated Linux virtual machine (`wazuh` at `192.168.99.130`) running **Ubuntu 24.04.5 LTS** (`4 vCPU`, `8 GB RAM`, `100 GB Disk`) was provisioned to host the all-in-one **Wazuh 4.14.10** stack (Server, Indexer, and Dashboard). To ensure complete forensic visibility for threat hunting—rather than relying solely on pre-built alert rules—**Wazuh Archives** and **Filebeat** ingestion were explicitly enabled so that all raw endpoint telemetry is indexed and searchable in the web console.

---

## 3. Implementation Methodology

### Step 1: Hypervisor & OS Provisioning
1. **Hypervisor Verification:** Installed VMware Workstation Pro and validated installer integrity using cryptographic hash verification (`SHA-256`).
2. **Guest VM Creation:** Provisioned `wazuh` (`Ubuntu 24.04.5 LTS`) with `4 processors`, `8 GB RAM`, `100 GB Hard Disk (SCSI)`, and `NAT` networking, enabling OpenSSH Server during installation for headless administrative access.
3. **System Hardening & Updates:** Connected via SSH (`ssh wazuh-admin@192.168.99.130`) and updated all OS repositories and packages:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

> **Hypervisor VM Specs & SSH Connection**  
> ![Wazuh Server VM and SSH](./screenshots/01_vm_and_ssh.png)

---

### Step 2: All-in-One Wazuh 4.14.10 Installation
Executed the official Wazuh installation assistant to deploy Wazuh Manager, Indexer, Filebeat, and Dashboard (`v4.14.10`) on a single node:
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
* **Credential Management:** Extracted and securely stored the generated `admin` password from the installation archive (`wazuh-install-files.tar`):
  ```bash
  sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
  ```
* **Verification:** Accessed the Wazuh Dashboard via `https://192.168.99.130` and confirmed all core services (`wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, `filebeat`) were active.

> **Wazuh Installation & Web Dashboard Login**  
> ![Wazuh Installation and Dashboard](./screenshots/01_wazuh_dashboard_login.png)

---

### Step 3: Enabling Full-Telemetry Archiving (`wazuh-archives-*`)
By default, Wazuh only forwards events that trigger a rule alert to the Indexer. For SOC threat hunting, raw non-alert events must also be retained.

1. **Modified Wazuh Manager Configuration (`/var/ossec/etc/ossec.conf`):**
   Enabled `logall` and `logall_json` inside the `<global>` block:
   ```xml
   <global>
     <jsonout_output>yes</jsonout_output>
     <alerts_log>yes</alerts_log>
     <logall>yes</logall>
     <logall_json>yes</logall_json>
     ...
   </global>
   ```
2. **Configured Filebeat Ingestion (`/etc/filebeat/filebeat.yml`):**
   Updated the Wazuh Filebeat module to ship `archives.json` to the Indexer:
   ```yaml
   filebeat.modules:
     - module: wazuh
       alerts:
         enabled: true
       archives:
         enabled: true
   ```
   > * **`Wazuh ossec.conf / filebeat.yml Configuration`:** ![wazuh_ossec.conf_filebeat.yml](./screenshots/01_wazuh_ossec.conf_filebeat.yml.jpg) 

3. **Restarted Core Services:**
   ```bash
   sudo systemctl restart wazuh-manager
   sudo systemctl restart filebeat
   ```
4. **Created Dashboard Index Pattern:**
   * Navigated to **Dashboard Management > Stack Management > Index Patterns > Create index pattern**.
   * Defined pattern: `wazuh-archives-*` with primary time field: `timestamp`.

> * **`wazuh-archives-*` Index Pattern:** ![Wazuh Archives Configuration](./screenshots/01_wazuh_archives_index.png)

---

### Step 4: State Preservation (Snapshot)
* Created a clean VMware snapshot named **`wazuh configured`** immediately after verifying archive ingestion to ensure rapid rollback capability during adversary simulation.


> * **VMware Snapshot Manager (`wazuh configured`):** ![VMware Baseline Snapshot](./screenshots/01_vmware_snapshot.png)

---

## 4. Validation & Troubleshooting Log


| Check / Test | Expected Result | Actual Status | Notes / Resolution |
| :--- | :--- | :--- | :--- |
| SSH Access to `wazuh` (`192.168.99.130`) | Successful login as `wazuh-admin` | `Pass` | Connected from host via NAT network. |
| Dashboard HTTPS Login (`https://192.168.99.130`) | Wazuh `4.14.10` Web UI loads | `Pass` | Authenticated with generated `admin` password. |
| `wazuh-archives-*` Index | Raw logs visible in **Discover** | `Pass` | Enabled `logall_json` + Filebeat archives module. |
| VM Snapshot Created | `wazuh configured` saved | `Pass` | Clean baseline captured prior to agent enrollment. |