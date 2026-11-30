# Project Documentation: Adversary Simulation, Telemetry Generation & Threat Hunting (Phase 3)

> **Document Purpose:** SOC Tier 1/2 threat-hunting and log-investigation report documenting simulated suspicious activity across `DESKTOP-VP4SBK2` (Windows 11 Pro) and `ubuntu-linux` (Ubuntu 24.04.5 LTS) and reconstructing the attack timeline using Wazuh `4.14.10` archives.

---

## 1. Investigation & Lab Metadata

| Field | Details |
| :--- | :--- |
| **Analyst Name** | `Anuj Kumar` |
| **Investigation Phase** | Phase 3 — Telemetry Generation & Log Correlation |
| **Investigation Date** | `[2026-11-29]` |
| **Windows Target Host** | `DESKTOP-VP4SBK2` • IP: `192.168.99.128` (Windows 11 Pro `26H2`) |
| **Time Window Analyzed - Windows** | `2026-11-29 16:32 IST – 16:48 IST` |
| **Linux Target Host** | `ubuntu-linux` • IP: `192.168.99.129` (Ubuntu `24.04.5 LTS`) |
| **Time Window Analyzed Linux** | `2026-11-29 16:32 IST – 16:48 IST` |
| **Wazuh Server** | `wazuh` • IP: `192.168.99.130` (Wazuh `4.14.10`) |
| **Index Searched** | `wazuh-archives-*` |

---

## 2. Summary
To validate detection visibility and build practical log-analysis skills, controlled enumeration, persistence, and lateral movement actions were executed across `DESKTOP-VP4SBK2` (`192.168.99.128`) and `ubuntu-linux` (`192.168.99.129`). Using the **Wazuh Discover** interface, raw Windows Security Event Logs, Windows Sysmon logs, Linux `sshd` authentication logs, and Linux Sysmon process logs were queried, parsed, and correlated to reconstruct the complete activity chain.

---

## 3. Scenario A: Windows Reconnaissance & Account Manipulation (`DESKTOP-VP4SBK2`)

### 3.1 Simulated Activity Executed
The following commands were executed on `DESKTOP-VP4SBK2` (`192.168.99.128`) to simulate host discovery and unauthorized privilege escalation:
1. **System & Network Enumeration:**
   ```cmd
   whoami
   ipconfig /all
   net user
   net localgroup administrators
   ```
   > * **Windows Command Prompt Execution:** ![Windows Activity Simulation](./screenshots/03_win_cmd_simulation_01.png)

2. **Account Tampering & Persistence:**
   * Enabled the built-in `Guest` account and assigned a password:
     ```cmd
     net user Guest /active:yes
     net user Guest <Password>
     ```
   * Created a rogue local account (`bluetester1`), added it to the local `Administrators` group, and subsequently deleted it to simulate cleanup/anti-forensics:
     ```cmd
     net user bluetester1 <Password> /add
     net localgroup administrators bluetester1 /add
     net user bluetester1 /delete
     ```
   > * **Windows Command Prompt Execution:** ![Windows Activity Simulation](./screenshots/03_win_cmd_simulation_02.png)





### 3.2 Windows Event Log & Sysmon Findings
By filtering `wazuh-archives-*` on `agent.name: "Alice-Win"` and inspecting `data.win.system.eventID`, the following forensic artifacts were identified:

| Event ID | Log Source | Event Description | Key Forensic Fields Identified |
| :--- | :--- | :--- | :--- |
| **4624** | Security | Successful Account Logon | `LogonType: 2` (Interactive console) vs. `LogonType: 10` (RemoteInteractive / RDP), Source IP (`192.168.99.128`), Target User SID (`Alice`). |
| **4720** | Security | A user account was created | `TargetUserName: bluetester1`, `TargetSid` (Relative ID / RID), `SubjectUserName` (actor). |
| **4722** | Security | A user account was enabled | `TargetUserName: Guest` (RID `-501`). |
| **4732** | Security | A member was added to a security-enabled local group | `MemberSid` matching `bluetester1`, `TargetUserName: Administrators` (`S-1-5-32-544`). |
| **4726** | Security | A user account was deleted | `TargetUserName: bluetester1`, confirming post-activity cleanup. |
| **1** | Sysmon | Process Creation | `CommandLine` arguments capturing exact `net.exe` and `net1.exe` child executions. |

> * **Time Window Simulated:** ![Windows Account Manipulation Events Time Window](./screenshots/03_win_account_events_time_window.png)

> **Windows Account Creation & Privilege Escalation Logs (Event IDs 4720, 4732, 4726)**   
> * **Windows Event 4720:** ![Windows  4720](./screenshots/03_win_account_event_4720_01.png)
![Windows 4720](./screenshots/03_win_account_event_4720_02.png)
> * **Windows Event 4732:** ![Windows  4732](./screenshots/03_win_account_event_4732_01.png)
![Windows 4732](./screenshots/03_win_account_event_4732_02.png)
> * **Windows Event 4726:** ![Windows Account Manipulation Events](./screenshots/03_win_account_event_4626_01.png)
![Windows Account Manipulation Events](./screenshots/03_win_account_event_4626_02.png)


> **Windows Logon Type Analysis (Event ID 4624)**  
> * **Windows Event 4624:** ![Windows Logon Type 4624](./screenshots/03_win_logon_4624_01.png)
![Windows Logon Type 4624](./screenshots/03_win_logon_4624_02.png)

---

## 4. Scenario B: Cross-Host SSH Brute-Force & Linux Post-Exploitation (`192.168.99.128` $\rightarrow$ `192.168.99.129`)

### 4.1 Simulated Activity Executed
From `DESKTOP-VP4SBK2` (`192.168.99.128`), SSH authentication attempts were initiated against `ubuntu-linux` (`192.168.99.129`):
1. **Failed Logins (Invalid User):** Attempted SSH logins using a non-existent username (`fakeuser`) to generate authentication failure telemetry (`ssh fakeuser@192.168.99.129`).
2. **Successful Compromise & Data Staging:** Logged in via SSH as the valid user `bob` (`ssh bob@192.168.99.129`) and executed discovery and credential-file exfiltration staging commands:
   ```bash
   ip a
   whoami
   cat /etc/passwd
   cat /etc/passwd > /tmp/loot.txt
   ```

> **SSH Attack & Data Staging Terminal Session**  
> * **SSH Attack:** ![SSH Lateral Movement and Staging](./screenshots/03_ssh_terminal_activity_01.png)
> * **Data Staging:** ![SSH Lateral Movement and Staging](./screenshots/03_ssh_terminal_activity_02.png)
> * ![SSH Lateral Movement and Staging](./screenshots/03_ssh_terminal_activity_03.png)

### 4.2 Linux SSH & Sysmon Session Correlation
Investigating `agent.name: "Bob-Linux"` in `wazuh-archives-*` demonstrated how authentication logs (`/var/log/auth.log`) and process execution logs (Sysmon for Linux) link together:
1. **Failed SSH Authentication (`auth.log`):**
   * Logs recorded `Failed password for invalid user fakeuser from 192.168.99.128 port <SRC_PORT> ssh2`, revealing the attacker's source IP (`192.168.99.128`) and ephemeral source port.
2. **Accepted SSH Session (`auth.log`):**
   * Recorded `Accepted password for bob from 192.168.99.128 port <SRC_PORT> ssh2` alongside the specific `sshd` Process ID (`PID`).
3. **Correlating Post-Login Commands via Sysmon:**
   * By inspecting surrounding documents around the `Accepted password` timestamp and matching the **Session ID / `sshd` parent process tree**, every subsequent command (`ip a`, `whoami`, `cat /etc/passwd`) was tied back to the exact remote SSH session from `192.168.99.128` rather than local console activity.

> **Failed & Accepted SSH Logs in Wazuh Discover**  
> * **Failed SSH Logs - Fakeuser :** ![Wazuh SSH Auth Logs Fakeuser](./screenshots/03_wazuh_ssh_auth_logs_fakeuser.png)
> * **Accepted SSH Logs - Bob :** ![Wazuh SSH Auth Logs Bob](./screenshots/03_wazuh_ssh_auth_logs_bob.png)

> **Correlated Linux Sysmon Process Creation (`cat /etc/passwd`)**  
> * ![Linux Sysmon Process Correlation](./screenshots/03_linux_sysmon_correlation_01.png)
![Linux Sysmon Process Correlation](./screenshots/03_linux_sysmon_correlation_02.png)
![Linux Sysmon Process Correlation](./screenshots/03_linux_sysmon_correlation_03.png)

---

## 5. Threat Hunting Summary & Analyst Takeaways
* **Key Investigation Insight (SID/RID & Logon Types):**
  * **SID Structure (`S-R-X-Y1-Y2-...-Yn`):** E.g., `S-1-5-21-677924109-1182079643-3588112947-1001`, where `S` = SID string, `R` = revision level, `X` = identifier authority, `Y` = subauthorities, and the trailing value is the **Relative Identifier (RID)** (`500` = Administrator, `501` = Guest, `502` = krbtgt, `>=1000` = custom accounts).
  * **Resolving Blank Account Names:** In **Event ID 4732** (member added to local group), if the target account name is blank (`-`), searching the target SID/RID in Wazuh resolves the exact user (`bluetester1`).
  * **Logon Types (`Event ID 4624`):** Distinguishes normal console access (**Type 2** Interactive) from lateral movement (**Type 3** Network/SMB, **Type 10** / **Type 7** RDP), alongside `Logon ID` / `Linked Logon ID` chains.
* **Key Investigation Insight (Session Correlation):**
  * Linking SSH authentication events (`Failed password`, `Accepted password`), `sshd` PIDs, and session IDs with Sysmon process execution (`CommandLine`, terminal session ID) and **View surrounding documents** reconstructs the full attack chain—from brute-force attempts (`fakeuser`) to post-login reconnaissance (`whoami`, `ip a`, `cat /etc/passwd`) and staging (`/tmp/loot.txt`).
* **Next Steps (Phase 4 Preview):**
  * Use validated, case-sensitive fields (`data.win.system.eventID`, `LogonType`, `CommandLine`, `sshd` source IPs) from `wazuh-archives-*` to build custom SOC visualizations and dashboards in **Wazuh 4.14.10**.

### Reference Notes
* **Event IDs Analyzed:** `4624` (Logon), `4720` (Account Created — Primary Group `513`, UAC flags e.g. `0x15`), `4722` (Account Enabled), `4732` (Added to Local Group), `4726` (Account Deleted).
* **Documentation:** [Ultimate Windows Security — Event ID 4726](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4726) | [Microsoft Learn — Security Identifiers (SID/RID)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)