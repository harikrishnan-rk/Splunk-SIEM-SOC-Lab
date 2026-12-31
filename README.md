# Splunk SIEM SOC Lab

A practical home SOC lab built using Splunk Enterprise to monitor Windows and Linux endpoints, investigate security events, and demonstrate Tier-1 SOC analyst workflows.

## Project Status

**Current Stage:** Initial SIEM deployment, endpoint monitoring, and Scenario 01 — Endpoint Authentication Monitoring completed.

**Next Stage:** Scenario 02 — Suspicious Process and Command Execution.

## Project Overview

This project demonstrates the deployment of a centralized SIEM environment using Splunk Enterprise, with Windows and Linux endpoints forwarding logs for security monitoring and investigation.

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

### Kali Linux Endpoint
- Installed Splunk Universal Forwarder.
- Verified rsyslog service is active.
- Configured monitoring of `/var/log/syslog` and `/var/log/auth.log`.
- Verified Linux system and authentication logs are indexed in Splunk.
## Security Monitoring Scenarios
## Security Monitoring Scenarios

### Scenario 01: Endpoint Authentication Monitoring
**Status:** Completed

- Monitor successful and failed authentication activity across Windows and Linux endpoints.
- Analyse Windows Security Event IDs 4624 and 4625.
- Investigate Linux SSH authentication failures and PAM authentication records.
- Detect and investigate repeated failed login attempts.
- Use Splunk searches to distinguish normal authentication activity from potentially suspicious events.

**Detailed Documentation:** [Scenario 01 — Endpoint Authentication Monitoring](scenarios/scenario-01-endpoint-authentication-monitoring/README.md)

### Scenario 02: Suspicious Process and Command Execution
**Status:** Planned

- Monitor potentially suspicious process and command execution activity across Windows and Linux endpoints.
- Investigate Windows PowerShell Operational logs and suspicious command execution.
- Review Linux command and authentication activity.
- Identify and investigate potentially suspicious endpoint activity using Splunk.

### Scenario 03: Network Reconnaissance and Threat Detection
**Status:** Planned

- Investigate network reconnaissance and port scanning activity.
- Monitor suspicious connection attempts and network-related events.
- Analyse activity generated from the Kali Linux testing environment.
- Correlate network-related activity with endpoint events using Splunk.


## Dashboards and Evidence

### Home SOC - Infrastructure Monitoring

A centralized Splunk dashboard providing an overview of Windows and Linux endpoint activity.

**Monitoring panels include:**
- Endpoint Log Activity
- Event Distribution
- Windows Security Monitoring
- Linux Authentication Monitoring
- PowerShell Activity Monitoring
- Recent Security Activity
- Windows Failed Login Monitoring

### Infrastructure Monitoring Dashboard

![Home SOC Infrastructure Dashboard](images/20-home-soc-infrastructure-dashboard.png)

This dashboard provides centralized visibility into Windows and Linux endpoint activity, security events, authentication activity, and PowerShell operations. Interactive drilldowns allow investigation of underlying events.

Dashboard screenshots and investigation evidence will be added as the scenarios are completed.

## Key Learnings
- Deploying and configuring a centralized SIEM using Splunk Enterprise.
- Installing and managing Splunk Universal Forwarders on Windows and Linux.
- Collecting and analysing Windows Security, PowerShell, and Linux authentication logs.
- Writing SPL queries to investigate security events.
- Building monitoring dashboards with interactive drilldowns.
- Investigating authentication activity and distinguishing normal events from potentially suspicious behaviour.
