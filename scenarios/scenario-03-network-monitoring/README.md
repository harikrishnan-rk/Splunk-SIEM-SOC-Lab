# Scenario 03 — Network Monitoring, Intrusion Detection and Endpoint Correlation

**Project:** Splunk SIEM Home SOC Lab  
**Scenario:** 03 — Network Monitoring and Intrusion Detection  
**Status:** Completed  
**SIEM Platform:** Splunk Enterprise 10.6.1.1  
**Network Monitoring:** Suricata 8.0.9  
**Environment:** VMware Workstation Pro – Bridged Network

---

## Scenario Objective

The objective of this scenario was to establish network visibility, detect reconnaissance activity and investigate network security events using Suricata and Splunk Enterprise.

The investigation focused on:

- Network traffic monitoring using Suricata.
- Network intrusion detection using custom detection rules.
- Nmap reconnaissance and TCP SYN port-scan detection.
- Centralized Suricata EVE JSON log ingestion into Splunk.
- Network traffic investigation using Splunk Search Processing Language (SPL).
- Windows Filtering Platform connection auditing.
- Correlation of network alerts with Windows Security events.
- Development of a network monitoring dashboard.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Server | Windows 11 – Splunk Enterprise |
| Splunk Version | 10.6.1.1 |
| Windows Endpoint | Windows 11 – `Windows-Client` |
| Linux Endpoint | Kali Linux |
| Network Monitoring | Suricata 8.0.9 |
| Kali Network Interface | `eth0` |
| Splunk Server IP | `192.168.1.50` |
| Windows Client IP | `192.168.1.60` |
| Kali Linux IP | `192.168.1.70` |
| Splunk Receiving Port | `9997` |
| Network Index | `network` |
| Suricata Sourcetype | `suricata:eve` |

---

## 01 — THE PROBLEM

Traditional endpoint monitoring provides visibility into authentication and process execution, but it does not provide a complete picture of network activity.

Network reconnaissance, suspicious connection attempts and traffic between endpoints need to be monitored and investigated to identify potentially suspicious behaviour.

This scenario focused on integrating network intrusion detection with centralized SIEM monitoring and correlating network observations with Windows security events.

## 02 — WHAT I BUILT

I integrated Suricata network monitoring with the existing Splunk SIEM environment to collect, forward and investigate network security events.

The implementation included:

**Network Monitoring and Intrusion Detection:**
- Installed and configured Suricata 8.0.9 on Kali Linux.
- Configured Suricata to monitor network traffic through interface `eth0`.
- Installed and validated Emerging Threats Open (ET Open) detection rules.
- Created a custom Suricata rule to detect TCP SYN port-scan activity.
- Generated controlled network reconnaissance traffic using Nmap.

**Centralized Log Collection and Investigation:**
- Configured Suricata EVE JSON logging.
- Forwarded Suricata events to Splunk Enterprise using Splunk Universal Forwarder.
- Created a dedicated Splunk index named `network`.
- Configured and verified the `suricata:eve` sourcetype.
- Developed SPL searches to investigate Suricata alerts, network flows, protocols, source addresses and destination ports.

**Windows Endpoint Correlation:**
- Enabled Windows Filtering Platform connection auditing.
- Investigated Windows Security Event ID `5157`.
- Correlated network activity from Kali Linux with security events on Windows-Client.

**Dashboard Development:**
- Extended the existing Home SOC – Infrastructure Monitoring dashboard.
- Added a dedicated Network Monitoring tab while retaining the existing Endpoint Monitoring tab.
- Created panels for Suricata alerts, network activity, destination ports, traffic timelines and reconnaissance detection.
  
### Evidence 01 — Kali Linux Splunk Universal Forwarder

The Splunk Universal Forwarder configuration on Kali Linux was verified using the `splunk list forward-server` command.

The output confirms that the configured forwarding destination is active:

- **Source endpoint:** Kali Linux (`192.168.1.70`)
- **Destination:** Splunk Enterprise (`192.168.1.50`)
- **Receiving port:** `9997`
- **Active forwarding destinations:** 1
- **Configured but inactive destinations:** None

This verifies that the Kali Universal Forwarder has an active forwarding destination configured for the central Splunk server.

![Kali Linux Splunk Universal Forwarder Configuration](evidence/01-kali-splunk-forwarder-active.png)

### Evidence 02 — Kali Linux Log Forwarding Verification

A test message was generated on the Kali Linux endpoint to verify the log forwarding pipeline.

The message was searched for in Splunk using:

```spl
index=main "SCENARIO03-FORWARDER-CHECK-20270101"
```

The search returned **one matching event**, confirming that the test message was collected and indexed successfully.

**Verified event details:**
- **Host:** `kali`
- **Source:** `/var/log/syslog`
- **Sourcetype:** `syslog`
- **Matching events:** 1
- **Destination Splunk Server:** `192.168.1.50`

This confirms successful syslog forwarding from Kali Linux to the central Splunk instance.

![Kali Linux Log Forwarding Verification](evidence/02-kali-current-log-forwarding-verified.png)

### Evidence 03 — Suricata Emerging Threats Open Rules Installation

The Emerging Threats Open (ET Open) ruleset was installed and loaded into Suricata to provide network threat detection capabilities.

The rule-loading output confirms:

- **Total rules loaded:** 69,856
- **Enabled rules:** 53,868
- **Disabled rules:** 16
- **Rules added:** 69,856
- **Rules removed:** 0
- **Rules modified:** 0

Suricata configuration and rule validation were performed using:

```bash
sudo suricata -T
```

The validation process completed successfully with the output `Done.`

This confirms that the ET Open rules were loaded and the Suricata configuration passed the validation test.

![Suricata ET Open Rules Installation and Validation](evidence/03-suricata-et-open-rules-installation.png)

### Evidence 04 — Suricata Service Running

The Suricata service status was checked on Kali Linux using:

```bash
sudo systemctl status suricata --no-pager -l
```

The output confirms that:

- **Service:** `suricata.service`
- **Description:** Suricata IDS/IDP daemon
- **Service status:** `active (running)`
- **Startup configuration:** Enabled
- **Suricata version:** 8.0.9
- **Main process:** Suricata-Main

The service was successfully started and was running as a systemd-managed process.

This verifies that Suricata was operational on the Kali Linux endpoint and ready for network monitoring.

![Suricata Service Running on Kali Linux](evidence/04-suricata-service-running.png)

### Evidence 05 — Nmap Host Discovery: Windows-Client

Nmap host discovery was performed from Kali Linux to identify the availability of the Windows monitoring endpoint.

The following command was executed:

```bash
sudo nmap -sn 192.168.1.60
```

The scan output confirmed:

- **Target IP:** `192.168.1.60`
- **Host status:** Up
- **Measured latency:** 0.00089 seconds
- **MAC Address:** `00:0C:29:1C:A7:20`
- **Network interface vendor:** VMware

Nmap identified the Windows-Client endpoint as reachable from Kali Linux.

This initial discovery confirmed network connectivity between the two lab endpoints before performing the TCP SYN scan and investigating the resulting network activity.

![Nmap Host Discovery of Windows Client](evidence/05-nmap-windows-client-host-discovery.png)

### Evidence 06 — Nmap TCP SYN Scan

A TCP SYN scan was performed from Kali Linux against the Windows-Client endpoint to examine the state of its TCP ports.

The following command was executed:

```bash
sudo nmap -sS -T3 -p 1-1000 192.168.1.60
```

**Scan parameters:**
- `-sS`: TCP SYN scan.
- `-T3`: Normal timing template.
- `-p 1-1000`: Scan TCP ports 1 through 1000.
- Target: `192.168.1.60` (Windows-Client).

**Scan results:**
- **Target status:** Host up.
- **Ports scanned:** 1,000 TCP ports.
- **Filtered ports:** 1,000.
- **Response:** No response from the scanned ports.

Nmap classified all 1,000 scanned ports as filtered because no response was received. This indicates that the scan could not determine the port states through the available responses.

The scan provided controlled reconnaissance traffic for evaluating Suricata's network detection capabilities.

![Nmap TCP SYN Scan Against Windows Client](evidence/06-nmap-tcp-syn-scan.png)

### Evidence 07 — Suricata Custom TCP SYN Port-Scan Detection

Suricata detected TCP SYN port-scan activity generated from Kali Linux against the Windows-Client endpoint using a custom detection rule.

The alert events were extracted from the Suricata EVE JSON log using:

```bash
sudo jq 'select(.event_type == "alert" and .alert.signature_id == 1000001)' /var/log/suricata/eve.json | tail -n 10
```

**Detection details:**

- **Alert signature:** `LOCAL ALERT Possible TCP SYN Port Scan from Kali to Windows-Client`
- **Signature ID (SID):** `1000001`
- **Rule revision:** `1`
- **Classification:** Attempted Information Leak
- **Severity:** `2`
- **Source IP:** `192.168.1.70` (Kali Linux)
- **Destination IP:** `192.168.1.60` (Windows-Client)
- **Protocol:** TCP

The custom rule successfully generated alerts for the controlled TCP SYN scanning activity.

The alert action is recorded as `allowed`, meaning Suricata observed and detected the traffic. It does not indicate that Suricata blocked the connection.

This demonstrates successful network reconnaissance detection using a custom Suricata rule.

![Suricata Custom TCP SYN Port Scan Alert](evidence/07-suricata-portscan-alert.png)

### Evidence 08 — Dedicated Splunk Network Index Configuration

A separate Splunk index named `network` was configured to store network security telemetry generated by Suricata.

The index configuration included:

- **Index name:** `network`
- **Index data type:** Events
- **Maximum index size:** 500 GB
- **Bucket size:** Automatic
- **Data integrity check:** Disabled

The dedicated index provides a separate storage location for network monitoring events, keeping Suricata telemetry logically separated from the existing endpoint and authentication logs.

Subsequent ingestion verification confirms that Suricata EVE JSON events were successfully indexed in `network`.

![Splunk Network Index Configuration](evidence/08-splunk-network-index-created.png)

### Evidence 09 — Suricata EVE JSON Log Ingestion Verification

Suricata EVE JSON events were searched in Splunk Enterprise to verify successful collection and indexing.

The following SPL query was used:

```spl
index=network sourcetype="suricata:eve"
| stats count AS Events by host sourcetype source
```

**Search results:**

- **Total events:** 8,178
- **Host:** `kali`
- **Sourcetype:** `suricata:eve`
- **Source:** `/var/log/suricata/eve.json`
- **Index:** `network`

The search returned 8,178 events from the Suricata EVE JSON log file.

This confirms that Suricata network telemetry was successfully forwarded from Kali Linux, received by Splunk Enterprise and indexed under the dedicated `network` index.

![Suricata EVE JSON Ingestion Verification in Splunk](evidence/09-suricata-eve-ingestion-verified.png)

### Evidence 10 — Custom Suricata Port-Scan Alerts in Splunk

The custom TCP SYN port-scan alerts generated by Suricata were investigated in Splunk using the following SPL query:

```spl
index=network sourcetype="suricata:eve" event_type=alert
| search alert.signature_id=1000001
| table _time src_ip dest_ip dest_port proto alert.signature alert.signature_id alert.action
| sort + _time
```

**Investigation results:**

- **Matching alerts:** 6
- **Source IP:** `192.168.1.70` (Kali Linux)
- **Destination IP:** `192.168.1.60` (Windows-Client)
- **Protocol:** TCP
- **Signature ID:** `1000001`
- **Alert signature:** `LOCAL ALERT Possible TCP SYN Port Scan from Kali to Windows-Client`
- **Alert action:** `allowed`

The six matching events show TCP connection attempts targeting different destination ports on Windows-Client.

The `allowed` action indicates that Suricata detected the traffic without blocking it. These alerts demonstrate successful detection and centralized investigation of the controlled reconnaissance activity.

![Suricata Port Scan Alerts in Splunk](evidence/10-suricata-portscan-alerts-in-splunk.png)

### Evidence 11 — Suricata Alert Overview in Splunk

A summary of Suricata alert events was generated in Splunk to examine the distribution of detected network events by alert signature.

The following SPL query was used:

```spl
index=network sourcetype="suricata:eve" event_type=alert
| stats count AS Total_Alerts by alert.signature alert.signature_id
| sort - Total_Alerts
```

**Alert summary:**

| Alert Signature | Signature ID | Events |
|---|---:|---:|
| SURICATA IPv4 invalid checksum | `2200073` | 74 |
| LOCAL ALERT Possible TCP SYN Port Scan from Kali to Windows-Client | `1000001` | 6 |
| **Total** | | **80** |

**Investigation observations:**

- A total of 80 Suricata alert events were identified.
- 74 events were associated with invalid IPv4 checksum detection.
- 6 events matched the custom TCP SYN port-scan detection rule.
- The six custom alerts correspond to the controlled reconnaissance activity from Kali Linux to Windows-Client.

The invalid-checksum alerts were kept separate from the custom reconnaissance findings. Checksum alerts can occur due to packet-capture and checksum-offloading behaviour and should not automatically be classified as malicious activity.

This overview demonstrates how Splunk can aggregate and categorize network detection events for further SOC investigation.

![Splunk Suricata Alert Overview](evidence/11-splunk-suricata-alert-overview.png)

### Evidence 12 — Nmap Network Flow Investigation

Suricata network flow records were analysed in Splunk to examine the traffic generated during the Nmap TCP SYN scan.

The following SPL query was used:

```spl
index=network sourcetype="suricata:eve" event_type=flow
src_ip="192.168.1.70"
dest_ip="192.168.1.60"
proto=TCP
| stats count AS Flow_Records
        dc(dest_port) AS Unique_Ports
        min(dest_port) AS Lowest_Port
        max(dest_port) AS Highest_Port
        values(flow.state) AS Flow_States
        values(flow.reason) AS Flow_Reasons
        sum(flow.pkts_toserver) AS Packets_To_Destination
        sum(flow.pkts_toclient) AS Packets_From_Destination
```

**Investigation results:**

| Field | Result |
|---|---:|
| Flow records | 6,000 |
| Unique destination ports | 1,000 |
| Lowest destination port | 1 |
| Highest destination port | 1,000 |
| Flow state | `new` |
| Flow reason | `timeout` |
| Packets to destination | 6,000 |
| Packets from destination | 0 |

**Investigation observations:**

- The flow records cover TCP traffic from Kali Linux (`192.168.1.70`) to Windows-Client (`192.168.1.60`).
- Traffic covered 1,000 distinct destination ports.
- The recorded flow state was `new`, with `timeout` as the flow termination reason.
- No packets were recorded in the reverse direction in the displayed aggregate results.

These findings are consistent with the Nmap scan results, where all 1,000 TCP ports were reported as filtered with no response.

This investigation demonstrates how Suricata flow telemetry can provide additional context about network reconnaissance activity beyond individual alert events.

![Nmap Network Flow Investigation in Splunk](evidence/12-splunk-nmap-network-flow-investigation.png)

### Evidence 13 — Windows Filtering Platform Connection Auditing

Windows Filtering Platform (WFP) connection auditing was enabled on the Windows monitoring endpoint to record permitted and blocked network connection activity.

The following command was executed in an elevated PowerShell session:

```powershell
auditpol /set /subcategory:"Filtering Platform Connection" /success:enable /failure:enable
```

The audit policy was then verified using:

```powershell
auditpol /get /subcategory:"Filtering Platform Connection"
```

**Verified configuration:**

- **Audit category:** Object Access
- **Audit subcategory:** Filtering Platform Connection
- **Success auditing:** Enabled
- **Failure auditing:** Enabled

This configuration enables Windows to generate auditing events for successful and blocked connection activity through Windows Filtering Platform.

These events provide additional endpoint-level network visibility and support correlation with Suricata network monitoring alerts in Splunk.

![Windows Filtering Platform Connection Audit Policy](evidence/13-windows-filtering-platform-audit-policy.png)

### Evidence 14 — Windows Blocked Inbound SMB Connection

Windows Security events were investigated in Splunk to identify network connections blocked by Windows Filtering Platform.

The search focused on Windows-Client and the relevant network filtering event IDs:

```spl
index=main host="Windows-Client"
sourcetype="WinEventLog:Security"
EventCode IN (5152,5156,5157)
earliest=-30m
Source_Address="192.168.1.70"
| table _time EventCode Application_Name Direction Source_Address Source_Port Destination_Address Destination_Port Protocol
| sort + _time
```

**Investigation results:**

- **Matching events:** 2
- **Windows Event ID:** `5157`
- **Application:** `System`
- **Direction:** Inbound
- **Source IP:** `192.168.1.70` (Kali Linux)
- **Source port:** `37274`
- **Destination IP:** `192.168.1.60` (Windows-Client)
- **Destination port:** `445` (SMB)
- **Protocol:** TCP (`6`)

Event ID `5157` indicates that Windows Filtering Platform blocked a connection.

The two events provide evidence of blocked inbound SMB-related connection attempts from Kali Linux to Windows-Client.

This endpoint-level evidence complements the Suricata network monitoring results and demonstrates how Windows security auditing can be used to investigate blocked network connections.

![Windows Blocked Inbound SMB Connection](evidence/14-windows-blocked-inbound-smb-connection.png)

### Evidence 15 — Suricata Controlled Connection Flow Investigation

Suricata flow records were searched in Splunk to examine selected TCP connections between the Kali Linux and Windows monitoring endpoints.

The following SPL query was used:

```spl
index=network sourcetype="suricata:eve"
src_ip="192.168.1.70"
dest_ip="192.168.1.60"
dest_port IN (445,3389,9999)
| table _time event_type src_ip dest_ip dest_port proto flow.state flow.reason
| sort _time
```

**Investigation results:**

- **Matching flow records:** 9
- **Source IP:** `192.168.1.70` (Kali Linux)
- **Destination IP:** `192.168.1.60` (Windows-Client)
- **Protocol:** TCP
- **Destination ports observed:** `445`, `3389`, `9999`
- **Flow state:** `new`
- **Flow reason:** `timeout`

**Investigation observations:**

- Six records involved destination port `445` (SMB).
- One record involved destination port `9999`.
- Two records involved destination port `3389` (RDP).
- All displayed flows had a `new` state and a `timeout` termination reason.

This investigation provides additional visibility into selected connection attempts and their recorded flow states. The timeout results do not establish that a connection was successfully established.

![Suricata Controlled Connection Flow Investigation](evidence/15-splunk-suricata-controlled-connection-flows.png)

### Evidence 16 — Controlled Network Connection Events

A time-filtered investigation was performed in Splunk to examine selected network connection attempts from Kali Linux to Windows-Client.

The search focused on destination ports `445`, `3389` and `9999` during the recorded investigation period.

**Investigation results:**

| Source Port | Destination Port | Protocol | Flow State | Flow Reason |
|---:|---:|---|---|---|
| 37274 | 445 | TCP | `new` | `timeout` |
| 49876 | 9999 | TCP | `new` | `timeout` |
| 44746 | 3389 | TCP | `new` | `timeout` |

**Common connection details:**
- **Source IP:** `192.168.1.70` (Kali Linux)
- **Destination IP:** `192.168.1.60` (Windows-Client)
- **Matching events:** 3

The results show three recorded TCP flow events involving SMB (445), port 9999 and RDP (3389).

All three flows have a `new` state and a `timeout` reason. These records do not demonstrate successful TCP connections.

Together with Windows Event ID 5157 findings, this investigation provides additional context for examining network connection attempts and endpoint filtering activity.

![Controlled Network Connection Events in Splunk](evidence/16-splunk-controlled-connection-events.png)

### Evidence 17 — Home SOC Infrastructure Monitoring Dashboard

The existing **Home SOC – Infrastructure Monitoring** dashboard was extended with a dedicated Network Monitoring tab to provide centralized visibility into network security events and traffic activity.

The dashboard retains the original Endpoint Monitoring tab and adds the following network monitoring panels:

**Suricata Alert Distribution**
- Summarizes detected alert categories, including invalid checksum and TCP SYN scan alerts.

**Network Activity Overview**
- Displays network event distribution by event type.

**Top 10 Destination Ports**
- Highlights destination ports with the highest recorded flow activity.

**Network Activity Timeline**
- Displays network flow activity over time.

**Source to Destination Traffic**
- Provides visibility into observed source addresses, destination addresses, destination ports, protocols and flow counts.

**Reconnaissance Detection Activity**
- Displays controlled TCP SYN scan detections from Kali Linux (`192.168.1.70`) targeting Windows-Client (`192.168.1.60`).

The dashboard brings Suricata network telemetry and the results of the reconnaissance investigation into a consolidated monitoring interface.

It provides an overview of network activity while allowing individual panels to be opened for more detailed investigation.

![Home SOC Infrastructure Monitoring - Network Monitoring Dashboard](evidence/Scenario03_Network_Monitoring_Dashboard.png)

## 03 — WHAT I FOUND

The investigation confirmed that Suricata successfully detected controlled network reconnaissance activity and that the resulting network telemetry was collected and searchable in Splunk.

### Network Monitoring Findings

- Suricata successfully loaded the Emerging Threats Open ruleset and ran on Kali Linux.
- The custom TCP SYN port-scan detection rule (SID `1000001`) generated six alerts during the controlled Nmap scan.
- The six alerts identified traffic from Kali Linux (`192.168.1.70`) to Windows-Client (`192.168.1.60`).
- Nmap reported all 1,000 scanned TCP ports as filtered, with no response.
- Splunk successfully indexed 8,178 Suricata EVE JSON events in the dedicated `network` index.

### Suricata Alert Analysis

A total of 80 Suricata alert events were identified in Splunk:

| Alert Category | Events |
|---|---:|
| Invalid IPv4 checksum | 74 |
| Custom TCP SYN port-scan detection | 6 |
| **Total** | **80** |

The invalid-checksum alerts were not treated as confirmed malicious activity. Packet capture and checksum-offloading behaviour can contribute to these alerts.

### Endpoint Correlation Findings

- Windows Filtering Platform auditing was enabled for successful and failed connection activity.
- Windows Security Event ID `5157` identified blocked inbound connection attempts.
- Two Event ID 5157 records showed inbound TCP traffic from Kali Linux (`192.168.1.70`) to Windows-Client (`192.168.1.60`) on destination port `445` (SMB).
- Suricata flow records provided additional visibility into connection attempts involving destination ports `445`, `3389` and `9999`.
- The investigated flow records showed `new` states and `timeout` reasons.

### Overall Investigation Result

The controlled reconnaissance activity was detected by Suricata and investigated through Splunk. Windows Filtering Platform auditing provided additional evidence of blocked inbound network connections.

The investigation demonstrated centralized network monitoring and endpoint correlation without evidence of a successful compromise.

## 04 — WHAT BROKE AND HOW I FIXED IT

During implementation, I focused on validating the network monitoring pipeline and ensuring that endpoint and network events could be investigated together.

### 1. Network Telemetry Collection

**Challenge:** Network monitoring data needed to be collected separately from the existing Windows and Linux endpoint logs.

**Resolution:** Configured Suricata EVE JSON forwarding through the Kali Linux Splunk Universal Forwarder and created a dedicated `network` index with the `suricata:eve` sourcetype. Verified ingestion through targeted SPL searches.

### 2. Network Detection Validation

**Challenge:** Network reconnaissance activity needed to be distinguishable from ordinary network telemetry.

**Resolution:** Configured a custom Suricata TCP SYN port-scan detection rule and performed controlled Nmap scans against Windows-Client. Verified the resulting alerts using signature ID `1000001` in Suricata and Splunk.

### 3. Windows Network Auditing

**Challenge:** Suricata network alerts alone did not establish whether Windows Filtering Platform blocked the corresponding connection attempts.

**Resolution:** Enabled Windows Filtering Platform connection auditing for Success and Failure, then investigated Windows Security Event ID `5157` in Splunk to identify blocked inbound connections.

### 4. Suricata Invalid Checksum Alerts

**Observation:** The investigation returned 74 invalid IPv4 checksum alerts alongside six custom TCP SYN port-scan alerts.

**Resolution:** Kept the checksum alerts separate from the reconnaissance findings rather than classifying all alerts as malicious. Packet capture and checksum-offloading behaviour were considered when interpreting these results.

## 05 — WHAT I'D DO NEXT

The current lab demonstrates network monitoring, intrusion detection and endpoint correlation. The following improvements would strengthen its detection and investigation capabilities:

- Develop additional Suricata detection rules for suspicious network activity and reconnaissance patterns.
- Refine alert filtering to reduce false positives and improve detection accuracy.
- Develop correlation searches combining Suricata alerts with Windows Security events.
- Configure Splunk alerting for repeated reconnaissance activity and suspicious connection patterns.
- Improve dashboard panels with severity-based alert summaries and investigation drilldowns.
- Explore automated response workflows while retaining manual investigation and validation.

These improvements would extend the lab from basic network visibility and detection towards a more mature Tier-1 SOC monitoring and investigation workflow.

---

## Scenario 03 — Completion Status

**Status: Completed**

Network monitoring, Suricata intrusion detection, centralized event ingestion, network investigation, Windows endpoint correlation and dashboard development have been completed and verified in the home SOC lab.

All testing was conducted in a controlled lab environment. No successful compromise was demonstrated.

