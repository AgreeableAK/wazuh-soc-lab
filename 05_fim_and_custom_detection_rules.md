# Project Documentation: File Integrity Monitoring (FIM) & Detection Engineering (Phase 5)

> **Document Purpose:** Technical implementation and validation report covering real-time File Integrity Monitoring (FIM) across Windows and Linux endpoints and authoring a custom Wazuh XML detection rule.

---

## 1. Project & Detection Engineering Metadata

| Field | Details |
| :--- | :--- |
| **Analyst Name** | `Anuj Kumar` |
| **Project Phase** | Phase 5 — File Integrity Monitoring & Custom Rule Engineering |
| **Windows Monitored Path** | `C:\CompanyData` |
| **Linux Monitored Path** | `/opt/company-data` |
| **Custom Rule ID** | `100100` |
| **Custom Rule Level** | `Level 10` |
| **Custom Rule Description** | `AgreeablAK - Windows Guest account was enabled` |
| **Reference Material** | MyDFIR — *Build a SOC Lab with Wazuh: File Integrity Monitor + Rules (Part 5)* |

---

## 2. Summary
To detect unauthorized tampering with sensitive files and catch adversary persistence techniques that bypass default alert thresholds, Phase 5 implemented two core detection engineering controls:
1. **Real-Time File Integrity Monitoring (FIM):** Configured Wazuh's `syscheck` module on both Windows and Linux agents to immediately alert upon file creation, modification, or deletion inside sensitive business directories (`company-data`).
2. **Custom Detection Rule Engineering:** Authored a custom XML rule in `/var/ossec/etc/rules/local_rules.xml` to trigger a high-severity alert whenever the built-in Windows **Guest** account (`Event ID 4722`) is enabled.

---

## 3. Part A: Cross-Platform File Integrity Monitoring (FIM)

### 3.1 Windows FIM Configuration
1. Created a sensitive test directory on the Windows endpoint (e.g., `C:\CompanyData` containing `payroll.txt` / test files).
2. Edited `C:\Program Files (x86)\ossec-agent\ossec.conf` inside the `<syscheck>` section to enable real-time monitoring:
   ```xml
   <syscheck>
     ...
     <directories realtime="yes">C:\CompanyData</directories>
   </syscheck>
   ```
3. Restarted `WazuhSvc` and tested detection by modifying and saving `payroll.txt`.

> **Windows FIM Dashboard File Events**   
![Windows FIM Events](./screenshots/05_windows_fim_events_01.png)

---

### 3.2 Linux FIM Configuration
1. Created the target directory `/opt/company-data` on the Ubuntu endpoint:
   ```bash
   sudo mkdir -p /opt/company-data
   ```
2. Edited `/var/ossec/etc/ossec.conf` on the Linux agent inside `<syscheck>`:
   ```xml
   <syscheck>
     ...
     <directories realtime="yes">/opt/company-data</directories>
   </syscheck>
   ```
3. Restarted `wazuh-agent` (`sudo systemctl restart wazuh-agent`) and tested detection by creating/modifying a file in `/opt/company-data`.

> **Linux FIM Dashboard File Events**  
![Linux FIM Events](./screenshots/05_linux_fim_events.png)

---

## 4. Part B: Custom Detection Rule Engineering (`local_rules.xml`)

### 4.1 Threat Hypothesis & Log Analysis
* **Threat Scenario:** By default, the local Windows `Guest` account (RID `-501`) is disabled. Adversaries occasionally enable `Guest` as a low-profile backdoor account.
* **Underlying Telemetry:** Enabling a Windows user generates **Windows Security Event ID `4722`** (`A user account was enabled`), where `win.eventdata.targetUserName` equals `Guest` (or `win.eventdata.targetSid` ends in `-501`).

### 4.2 Custom Rule Implementation
Added the custom rule block to `/var/ossec/etc/rules/local_rules.xml` on `wazuh-server` (via SSH or **Wazuh Dashboard > Server Management > Rules > Custom rules**):

```xml

<group name="windows,account_management,">

  <rule id="100100" level="10">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4722$</field>
    <field name="win.eventdata.targetUserName" type="pcre2">^Guest$</field>
    <description>AgreeableAK - Windows Guest account has been enabled.</description>
    <mitre>
      <id>T1098</id>
    </mitre>
    <group>account_enabled,guest_account,</group>
  </rule>

</group>

```

1. Saved `local_rules.xml` and restarted the manager:
   ```bash
   sudo systemctl restart wazuh-manager
   ```
2. **Validation Test:** Opened Local Users and Groups (`lusrmgr.msc`) or Command Prompt (`net user Guest /active:yes`) on the Windows VM, enabled the `Guest` account, and verified the custom alert fired in **Wazuh Discover / Security Events**.

> **Custom Rule XML in `local_rules.xml`**  
![Custom Rule XML Definition](./screenshots/05_custom_rule_xml.png)

> **Triggered Custom Alert in Wazuh Dashboard**  
![Custom Guest Account Alert Triggered](./screenshots/05_custom_rule_triggered.png)

---

## 5. Detection Engineering Verification Summary

| Control Tested | Target Host | Trigger Action | Expected Alert / Telemetry | Verification Status |
| :--- | :--- | :--- | :--- | :--- |
| Windows Real-Time FIM | `Alice-Win` | Modified file in `company-data` | `syscheck` file modified alert with hashes | `Verified` |
| Linux Real-Time FIM | `Bob-Linux` | Created/edited file in `/opt/company-data` | `syscheck` file added/modified alert | `Verified` |
| Custom Rule (`Guest` Enabled) | `Alice-Win` | Enabled local `Guest` account (`Event 4722`) | Custom Rule ID `100100` Level `10` alert | `Verified` |