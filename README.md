# Splunk SIEM SOC Lab

A practical home SOC lab built using Splunk Enterprise to monitor Windows and Linux endpoints, investigate security events, and demonstrate Tier-1 SOC analyst workflows.

## Project Status

**Completed:** Initial SIEM deployment, endpoint monitoring, and Scenarios 01, 02, and 03.

**Next Stage:** Further detection engineering, alert tuning, and SOC investigation improvements.

## Project Overview

This project demonstrates the deployment of a centralized SIEM environment using Splunk Enterprise, with Windows and Linux endpoints forwarding logs for security monitoring and investigation.

The lab focuses on practical SOC investigation workflows, including authentication monitoring, process and command execution analysis, and network threat detection.

## Lab Architecture

The lab consists of three virtual machines hosted in VMware Workstation Pro:

| VM | Operating System | Role | IP Address |
|---|---|---|---|
| VM2 | Windows 11 | Splunk Enterprise Server | 192.168.1.50 |
| VM3 | Windows 11 | Windows Monitoring Endpoint | 192.168.1.60 |
| VM4 | Kali Linux | Linux Monitoring Endpoint | 192.168.1.70 |

Splunk Universal Forwarders collect and forward endpoint logs to Splunk Enterprise over TCP port 9997.

### Network Architecture

![Splunk SOC Lab Architecture](images/splunk-soc-architecture.png)

## Technologies Used

- **SIEM:** Splunk Enterprise 10.6.1.1
- **Log Collection:** Splunk Universal Forwarder 10.9.0.3
- **Virtualization:** VMware Workstation Pro
- **Operating Systems:** Windows 11 and Kali Linux
- **Log Forwarding:** TCP 9997
- **Search and Analysis:** Splunk Search Processing Language (SPL)

## Lab Setup

### Splunk Enterprise Server

- Installed and configured Splunk Enterprise.
- Enabled receiving on TCP port 9997.
- Created the `main` index for centralized log collection.

### Windows Endpoint

- Installed Splunk Universal Forwarder.
- Configured collection of Windows Security, System, and Application logs.
- Enabled PowerShell Operational event collection.
- Monitored Windows process creation and PowerShell activity.

### Kali Linux Endpoint

- Installed Splunk Universal Forwarder.
- Verified rsyslog service is active.
- Configured monitoring of `/var/log/syslog` and `/var/log/auth.log`.
- Verified Linux system, authentication, and sudo activity logs are indexed in Splunk.

## Security Monitoring Scenarios

### Scenario 01: Endpoint Authentication Monitoring

**Status:** Completed

**Investigation Focus:** Who tried to access the system?

- Monitor successful and failed authentication activity across Windows and Linux endpoints.
- Analyse Windows Security Event IDs 4624 and 4625.
- Investigate Linux SSH authentication failures and PAM authentication records.
- Detect and investigate repeated failed login attempts.
- Use Splunk searches to distinguish normal authentication activity from potentially suspicious events.

**Detailed Documentation:** [Scenario 01 — Endpoint Authentication Monitoring](scenarios/scenario-01-endpoint-authentication-monitoring/README.md)

### Scenario 02: Suspicious Process and Command Execution

**Status:** Completed

**Investigation Focus:** What executed on the system?

- Monitor Windows process creation using Security Event ID 4688.
- Investigate PowerShell Script Block Logging through Event ID 4104.
- Analyse PowerShell command execution and execution-policy bypass activity.
- Correlate process creation events with PowerShell script-block evidence.
- Monitor Linux sudo activity and privileged command execution.
- Use Splunk searches to investigate process and command execution across Windows and Linux endpoints.

**Detailed Documentation:** [Scenario 02 — Suspicious Process and Command Execution](scenarios/scenario-02-suspicious-process-command-execution/README.md)

### Scenario 03: Network Monitoring, Intrusion Detection and Endpoint Correlation

**Status:** Completed

**Investigation Focus:** What network activity is occurring, and does it indicate suspicious behaviour?

- Installed and configured Suricata IDS on the Kali Linux monitoring endpoint.
- Installed and validated the Emerging Threats Open ruleset.
- Generated controlled network reconnaissance activity using Nmap.
- Created and tested a custom Suricata rule to detect TCP SYN port scanning.
- Forwarded Suricata EVE JSON logs to Splunk and configured a dedicated network index.
- Investigated network alerts, flow records, source and destination details, and destination ports using SPL.
- Enabled Windows Filtering Platform connection auditing and investigated blocked inbound connection events (Event ID 5157).
- Correlated network activity from Kali Linux with Windows endpoint security events.
- Built a Network Monitoring dashboard tab in Splunk.

**Detailed Documentation:** [Scenario 03 — Network Monitoring, Intrusion Detection and Endpoint Correlation](scenarios/scenario-03-network-monitoring/README.md)

## Dashboards and Evidence

### Home SOC - Infrastructure Monitoring

A centralized Splunk dashboard providing visibility into Windows and Linux endpoint activity, authentication events, process execution, and network security monitoring.

The dashboard contains two monitoring tabs:

**Endpoint Monitoring**

- Endpoint Log Activity
- Event Distribution
- Windows Security Monitoring
- Linux Authentication Monitoring
- PowerShell Activity Monitoring
- Recent Security Activity
- Windows Failed Login Monitoring

**Network Monitoring**

- Suricata Alert Distribution
- Network Activity Overview
- Top 10 Destination Ports
- Network Activity Timeline
- Source to Destination Traffic
- Reconnaissance Detection Activity

### Infrastructure Monitoring Dashboard

![Home SOC Infrastructure Dashboard](images/20-home-soc-infrastructure-dashboard.png)

Provides centralized visibility into Windows and Linux endpoint activity, authentication events, and PowerShell operations. Interactive drilldowns allow investigation of underlying events.

### Network Monitoring Dashboard

![Network Monitoring Dashboard](scenarios/scenario-03-network-monitoring/evidence/Scenario03_Network_Monitoring_Dashboard.png)

Provides visibility into Suricata alerts, network flows, destination ports, traffic patterns, and reconnaissance detection activity. It supports investigation of network events and correlation with Windows endpoint security logs.

Detailed investigation procedures, findings, and supporting evidence are maintained in the individual scenario documentation.

## Key Learnings

- Deploying and configuring a centralized SIEM using Splunk Enterprise.
- Installing and managing Splunk Universal Forwarders on Windows and Linux.
- Collecting and analysing Windows Security, PowerShell, and Linux system logs.
- Monitoring authentication activity and identifying repeated failed login attempts.
- Investigating Windows process creation and PowerShell command execution.
- Monitoring Linux sudo activity and privileged command execution.
- Writing SPL queries to investigate and correlate security events.
- Building monitoring dashboards with interactive drilldowns.
- Distinguishing normal endpoint activity from potentially suspicious behaviour.
- Deploying and configuring Suricata IDS for network monitoring.
- Installing and validating Emerging Threats Open detection rules.
- Forwarding and analysing Suricata EVE JSON events in Splunk.
- Investigating network reconnaissance and TCP SYN port-scan activity.
- Analysing network flow records and distinguishing observed traffic from successful connections.
- Correlating network alerts with Windows Filtering Platform security events.
- Building network monitoring dashboards for SOC investigation.
