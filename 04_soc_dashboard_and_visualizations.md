# Project Documentation: Custom SOC Dashboard & Telemetry Visualization (Phase 4)

> **Document Purpose:** Technical documentation detailing the design and construction of a custom SOC analyst monitoring dashboard in Wazuh using `wazuh-archives-*` telemetry panels.

---

## 1. Project & Dashboard Metadata
*Update the placeholders below with your personal details, dashboard title, and index parameters.*

| Field | Details |
| :--- | :--- |
| **Analyst Name** | `Anuj Kumar` |
| **Project Phase** | Phase 4 — SOC Visualization & Dashboard Engineering |
| **Dashboard Title** | `AgreeableAK Basic SOC Activity Overview` |
| **Data Source / Index** | `wazuh-archives-*` |
| **Default Time Range** | `Last 24 Hours` |

---

## 2. Summary
Raw log querying in **Discover** is essential for deep threat hunting, but Tier 1 SOC analysts rely on visual dashboards for rapid situational awareness and anomaly spotting across endpoints. In Phase 4, the telemetry generated in Phase 3 was transformed into a custom three-panel **SOC Activity Overview Dashboard** tracking failed Windows logons, authentication trends over time, and Linux SSH brute-force activity.

---

## 3. Dashboard Architecture & Visualization Panels

### Panel 1: Failed Windows Logon Counter (Metric Visualization)
* **Visualization Type:** `Metric` (Single-value KPI counter)
* **Index Pattern:** `wazuh-archives-*`
* **Objective:** Provide an immediate high-level count of failed Windows authentication attempts (`Event ID 4625`) across monitored Windows endpoints.
* **Query / Filter Logic:**
  * Filtered on Windows agent (`agent.name: "Alice-Win"`) and Windows failed logon event ID (`data.win.system.eventID: "4625"`).
* **Aggregation:** `Count` of matching documents over the active time picker window.

> **Panel 1: Failed Windows Logon Metric Configuration**  
> * ![Failed Windows Logon Metric](./screenshots/04_panel1_metric_win_logon.png)

---

### Panel 2: Authentication / Event Activity Over Time (Line Chart Visualization)
* **Visualization Type:** `Line` Chart (Time-series trend)
* **Index Pattern:** `wazuh-archives-*`
* **Objective:** Visualize spikes in authentication failures or suspicious endpoint activity across time intervals to distinguish automated brute-force bursts from normal baseline noise.
* **Axis & Bucket Configuration:**
  * **Y-Axis (Metrics):** `Count`
  * **X-Axis (Buckets):** `Date Histogram` on field `timestamp` (Interval: `Auto` / `Minute` / `Hour`).
  * **Split Series (Optional):** `Terms` aggregation on `agent.name` or `data.win.system.eventID` to compare endpoints side by side.

> **Panel 2: Time-Series Line Chart Configuration**  
> * ![Activity Time Series Line Chart](./screenshots/04_panel2_line_chart.png)

---

### Panel 3: Linux SSH Authentication Activity (Data Table Visualization)
* **Visualization Type:** `Data Table`
* **Index Pattern:** `wazuh-archives-*`
* **Objective:** Summarize failed SSH login attempts (`Failed password`) targeting the Linux server, broken down by target agent, targeted username, and source attacker IP address.
* **Query / Filter Logic:**
  * Filtered for Linux agent (`agent.name: "<LINUX_HOST>"`) and SSH authentication failure strings (`full_log: "Failed password"` or `data.srcip` / `decoder.name: "sshd"`).
* **Bucket Configuration (Split Rows):**
  1. **Row Bucket 1:** `Terms` on `agent.name` (Target Linux Host)
  2. **Row Bucket 2:** `Terms` on `data.srcip` (Attacker Source IP)
  3. **Row Bucket 3:** `Terms` on `data.dstuser` (Targeted Username, e.g., `fakeuser`)
  4. **Metric:** `Count` of failed attempts per combination.

> **Panel 3: Linux SSH Authentication Data Table**  
> * ![Linux SSH Auth Data Table](./screenshots/04_panel3_ssh_data_table.png)

---
### Panel 4: Top Executed Processes & Living-off-the-Land (LOLBins)
* **Visualization Type:** Horizontal Bar
* **Index Pattern:** `wazuh-archives-*`
* **DQL Filter:** `data.win.system.eventID: 1 OR rule.groups: "sysmon"`
* **Metrics (Y-Axis):** `Count`
* **Buckets (Split Series):**
  * **Primary:** `Terms` on `data.win.eventdata.commandLine` (Order: `Descending`, Size: `10`)
  * **Sub-Aggregation:** `Terms` on `agent.name` (Size: `5`)
* **Analyst Purpose:** Surfaces suspicious discovery and administrative command executions (such as `net.exe`, `whoami.exe`, `reg.exe`, and Linux reconnaissance utilities) across `Alice-Win` (`DESKTOP-VP4SBK2`) and `Bob-Linux` (`ubuntu-linux`).

> **Top Executed Processes Horizontal Bar**  
> * ![Panel 4 - Top Executed Processes](./screenshots/04_panel4_top_processes.png)

---

### Panel 5: Real-Time File Integrity Monitoring (FIM) Changes
* **Visualization Type:** Pie
* **Index Pattern:** `wazuh-alerts-*` (or `wazuh-archives-*`)
* **DQL Filter:** `rule.groups: "syscheck"`
* **Metrics (Slice Size):** `Count`
* **Buckets (Split Slices):**
  * **Inner Ring:** `Terms` on `syscheck.event` (`added`, `modified`, `deleted` — Size: `5`)
  * **Outer Ring (Optional):** `Terms` on `agent.name`
* **Analyst Purpose:** Tracks unauthorized file creation, modification, or deletion events within monitored directories (`C:\company-data` on Windows and `/opt/company-data` on Ubuntu).

> **[Screenshot Placeholder: Real-Time FIM Changes Pie Chart]**  
> * **Markdown Image Tag:** ![Panel 5 - Real-Time FIM Changes](./screenshots/04_panel5_fim_changes.png)

---

### Panel 6: Active Response Containment Actions
* **Visualization Type:** Data Table
* **Index Pattern:** `wazuh-alerts-*`
* **DQL Filter:** `rule.groups: "active_response"` (or `rule.description: *"firewall-drop"*`)
* **Metrics:** `Count`
* **Buckets (Split Rows):**
  1. `Date Histogram` on `timestamp`
  2. `Terms` on `agent.name` (`Bob-Linux`)
  3. `Terms` on `data.srcip` (`192.168.99.128`)
  4. `Terms` on `rule.description`
* **Analyst Purpose:** Provides an auditable SOAR/XDR containment log verifying automated `firewall-drop` (`iptables`) IP blocks triggered when SSH brute-force thresholds are breached.

> **[Screenshot Placeholder: Active Response Containment Data Table]**  
> * **Markdown Image Tag:** ![Panel 6 - Active Response Containment](./screenshots/04_panel6_active_response.png)

---

### Panel 7: Successful Logons by Endpoint & Session Activity
* **Visualization Type:** Vertical Bar
* **Index Pattern:** `wazuh-archives-*`
* **DQL Filter:** `data.win.system.eventID: 4624 OR "Accepted password"`
* **Metrics (Y-Axis):** `Count`
* **Buckets:**
  * **X-Axis:** `Date Histogram` on `timestamp`
  * **Split Series:** `Terms` on `agent.name` (`Alice-Win`, `Bob-Linux` — Size: `10`, `Show missing values` enabled; or `data.win.eventdata.logonType` for Windows logon type breakdown)
* **Analyst Purpose:** Correlates successful Windows logons (`4624`) and SSH sessions (`Accepted password`) over time to establish baseline access patterns and detect anomalous authentication spikes.

> **Successful Logons Vertical Bar**  
> * ![Panel 7 - Successful Logons](./screenshots/04_panel7_successful_logons.png)

---

### Panel 8: Endpoint Health & Event Volume by Agent
* **Visualization Type:** Pie (Donut mode enabled under **Options**)
* **Index Pattern:** `wazuh-archives-*`
* **DQL Filter:** `*`
* **Metrics (Slice Size):** `Count`
* **Buckets (Split Slices):** `Terms` on `agent.name` (`Bob-Linux`, `Alice-Win`, `wazuh` — Order: `Descending`, Size: `5`)
* **Analyst Purpose:** Monitors continuous log ingestion health across all enrolled agents and the central Wazuh Manager (`192.168.99.130`) to quickly identify silent endpoints or telemetry pipeline drops.

> **Endpoint Health & Event Volume Donut Chart**  
> * ![Panel 8 - Endpoint Health & Volume](./screenshots/04_panel8_endpoint_health.png)

---

## 4. Complete SOC Dashboard Deliverable

All visualizations were saved and arranged into a unified executive dashboard titled **`AgreeableAK Basic SOC Activity Overview`**.

> **Full Custom SOC Dashboard Overview (Deliverable #1)**  
> ![Complete SOC Dashboard Overview](./screenshots/04_full_soc_dashboard.png)

---

## 5. Analyst Verification & Tuning Notes

| Panel Name | Visualization Type | Primary Filter / Field | Operational Value for Tier 1 SOC |
| :--- | :--- | :--- | :--- |
| Failed Windows Logons | Metric | `data.win.system.eventID: 4625` | Rapidly flags password spraying or credential stuffing against Windows hosts. |
| Event Activity Timeline | Line Chart | `timestamp` (Date Histogram) | Reveals sudden bursts/spikes in authentication or process events. |
| Linux SSH Auth Activity | Data Table | `agent.name` + `Failed password` | Identifies top attacking source IPs and targeted Linux accounts for blocking. |
| Top Executed Processes & LOLBins | Horizontal Bar | `data.win.system.eventID: 1 OR rule.groups: "sysmon"` (`data.win.eventdata.commandLine`, `agent.name`) | Highlights command-line discovery, account manipulation (`net user`), and living-off-the-land binary abuse across endpoints. |
| Real-Time FIM File Changes | Pie | `rule.groups: "syscheck"` (`syscheck.event`, `agent.name`) | Detects unauthorized file creation, modification, or deletion in monitored paths (`C:\company-data`, `/opt/company-data`). |
| Active Response Containment Actions | Data Table | `rule.groups: "active_response"` (`timestamp`, `agent.name`, `data.srcip`, `rule.description`) | Confirms automated `firewall-drop` (`iptables`) blocks are firing and blocking offending source IPs. |
| Successful Logons by Endpoint & Session Activity | Vertical Bar | `data.win.system.eventID: 4624 OR "Accepted password"` (`timestamp`, `agent.name`) | Tracks successful Windows logons and SSH sessions over time to spot off-hours or lateral access anomalies. |
| Endpoint Health & Event Volume by Agent | Pie (Donut) | `*` on `wazuh-archives-*` (`agent.name`) | Exposes silent or disconnected agents (`Alice-Win`, `Bob-Linux`, `wazuh`) and telemetry ingestion gaps. |

### Tuning & Verification Notes
* **Index Selection (`wazuh-archives-*` vs. `wazuh-alerts-*`):** Use `wazuh-archives-*` for raw Sysmon (`eventID: 1`), `4624` logons, and `SSH` session hunting, and `wazuh-alerts-*` for high-signal rule hits like `syscheck` and `active_response`.
* **Case Sensitivity & Field Refresh:** Keep DQL field names exact (such as `eventID`), and refresh the `wazuh-archives-*` index pattern under **Dashboard Management → Index Patterns** if a newly indexed field does not appear in bucket dropdowns.
* **Noise Reduction:** Exclude routine background services or repeated baseline noise with DQL filters (for example, `NOT data.win.eventdata.image: "*\\MsMpEng.exe"`) once you verify your lab test events appear as expected.