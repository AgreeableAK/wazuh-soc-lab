# Project Documentation: Automated Incident Containment via Wazuh Active Response (Phase 6)

> **Document Purpose:** Technical implementation and testing report documenting automated SOAR-style containment using Wazuh `4.14.10` Active Response (`firewall-drop`) to block SSH brute-force attacks in real time.

---

## 1. Project & Active Response Metadata

| Field | Details |
| :--- | :--- |
| **Analyst Name** | `Amuj Kumar` |
| **Project Phase** | Phase 6 — Automated Containment (Wazuh Active Response) |
| **Target Protected Host** | `ubuntu-linux` • IP: `192.168.99.129` (Ubuntu `24.04.5 LTS`) |
| **Simulated Attacker Host** | `DESKTOP-VP4SBK2` • IP: `192.168.99.128` (Windows 11 Pro `26H2`) |
| **Wazuh Manager Host** | `wazuh` • IP: `192.168.99.130` (Wazuh `4.14.10`) |
| **Triggering Rule ID(s)** | `100101` — *Multiple SSH login failures observed from the same source IP* |
| **Active Response Command** | `firewall-drop` |
| **Execution Location** | `local` (Agent where the event occurred: `ubuntu-linux`) |
| **Reference Material** | MyDFIR — *Build a SOC Lab with Wazuh: Active Response (Part 6)* |

---

## 2. Summary
Up to Phase 5, the Wazuh `4.14.10` SIEM acted purely as a detection and visibility layer. In Phase 6, **Wazuh Active Response** was configured on the Wazuh Manager (`192.168.99.130`) to transition from passive alerting to automated containment. When an attacker on `DESKTOP-VP4SBK2` (`192.168.99.128`) initiates repeated failed SSH logins against `ubuntu-linux` (`192.168.99.129`) and triggers a custom rule (`Rule 100101`), the manager instructs the Linux agent to automatically execute the `firewall-drop` script—injecting an `iptables` `DROP` rule to sever `192.168.99.128`'s network access immediately.

Note: Wazuh also has a default SSH brute-force rule (`Rule 5763`) but this lab uses a custom rule which detect a 3 consicutive failed login within 120 sec.
---

## 3. Active Response Workflow Architecture

```
1. Attacker: DESKTOP-VP4SBK2 ---[Repeated Failed SSH Logins]---> 2. Target: ubuntu-linux
   (192.168.99.128)                                                (192.168.99.129 - sshd)
                                                                          |
4. ubuntu-linux Agent executes <--[Active Response: Rule 100101]--- 3. Wazuh Manager (wazuh)
   firewall-drop (iptables)                                          (192.168.99.130)
          |
          v
5. 192.168.99.128 Blocked at Host Firewall (Connection Timed Out / Refused)
```

---

## 4. Implementation & Configuration Steps

### Step 1: Baseline SSH Brute-Force Alert Verification
1. Initiated repeated failed SSH login attempts from `DESKTOP-VP4SBK2` (`192.168.99.128`) toward `ubuntu-linux` (`192.168.99.129`):
   ```powershell
   ssh invaliduser@192.168.99.129
   ```
2. Verified in **Wazuh Discover / Security Events** that Wazuh correlated the consecutive authentication failures into a brute-force alert (**Rule ID `100101`**: *Multiple SSH login failures observed from the same source IP*) containing the attacker's `data.srcip: 192.168.99.128`.

> **Custom rule (`Rule 100101`) Before Active Response**  
![SSH Brute Force Alert](./screenshots/06_ssh_bruteforce_alert.png)

---

### Step 2: Enabling `firewall-drop` in `ossec.conf`
1. Connected to `wazuh` (`192.168.99.130`) via SSH (`ssh wazuh-admin@192.168.99.130`) and opened `/var/ossec/etc/ossec.conf`.
2. Located the `<command>` definition for `firewall-drop` and configured an `<active-response>` block targeting the SSH brute-force rule:
   ```xml
   <active-response>
     <disabled>no</disabled>
     <command>firewall-drop</command>
     <location>local</location>
     <rules_id>100101</rules_id>
     <timeout>120</timeout>
   </active-response>
   ```
   * **`<disabled>no</disabled>`:** Activates the response policy.
   * **`<command>firewall-drop</command>`:** Uses Wazuh's built-in cross-platform firewall blocking binary (`iptables` on Ubuntu `24.04.5 LTS`).
   * **`<location>local</location>`:** Executes the block directly on the targeted agent (`ubuntu-linux`) rather than on the Wazuh Manager.
   * **`<rules_id>100101</rules_id>`:** Fires automatically whenever Rule `100101` triggers.
3. Restarted `wazuh-manager` and verified loaded active response scripts using `agent_control`:
   ```bash
   sudo systemctl restart wazuh-manager
   sudo /var/ossec/bin/agent_control -L
   ```

> **`ossec.conf` Active Response Block & `agent_control -L` Output**  
 ![Active Response Configuration](./screenshots/06_active_response_config.png)

---

### Step 3: Live Attack Simulation & Automated Containment Proof
1. Re-ran failed SSH login attempts from `DESKTOP-VP4SBK2` (`192.168.99.128`) against `ubuntu-linux` (`192.168.99.129`).
2. Once the failure threshold was crossed:
   * Subsequent SSH connection attempts from `192.168.99.128` immediately stalled/timed out (`Connection timed out`).
   * On `ubuntu-linux`, inspected the host firewall rules (`iptables`) and Wazuh Active Response log (`/var/ossec/logs/active-responses.log`) to confirm the dynamic `DROP` rule was inserted for `192.168.99.128`:
     ```bash
     sudo iptables -L -n -v
     sudo cat /var/ossec/logs/active-responses.log
     ```
3. Waited for the `<timeout>` period to expire and verified SSH connectivity from `192.168.99.128` was restored.

> **Attacker Connection Timeout & Linux `iptables` / `active-responses.log` Proof**  
![Active Response Block Verification](./screenshots/06_iptables_drop_proof.png)

> **Active Response Triggered Event in Wazuh Dashboard**  
![Wazuh Dashboard Active Response Alert](./screenshots/06_wazuh_ar_dashboard_alert.png)

---

## 5. Operational Risk & SOC Engineering Notes
* **Preventing Self-DoS / Whitelisting:** In production SOC environments, critical infrastructure IPs (domain controllers, vulnerability scanners, SIEM servers, jump hosts) must be added to `<white_list>` inside `<global>` in `ossec.conf` so an attacker spoofing or pivoting from internal infrastructure cannot cause Wazuh to sever core services.