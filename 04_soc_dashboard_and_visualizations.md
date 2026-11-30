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

## 4. Complete SOC Dashboard Deliverable

All three visualizations were saved and arranged into a unified executive dashboard titled **`AgreeableAK Basic SOC Activity Overview`**.

> **Full Custom SOC Dashboard Overview (Deliverable #1)**  
> ![Complete SOC Dashboard Overview](./screenshots/04_full_soc_dashboard.png)

---

## 5. Analyst Verification & Tuning Notes

| Panel Name | Visualization Type | Primary Filter / Field | Operational Value for Tier 1 SOC |
| :--- | :--- | :--- | :--- |
| Failed Windows Logons | Metric | `data.win.system.eventID: 4625` | Rapidly flags password spraying or credential stuffing against Windows hosts. |
| Event Activity Timeline | Line Chart | `timestamp` (Date Histogram) | Reveals sudden bursts/spikes in authentication or process events. |
| Linux SSH Auth Activity | Data Table | `agent.name` + `Failed password` | Identifies top attacking source IPs and targeted Linux accounts for blocking. |
