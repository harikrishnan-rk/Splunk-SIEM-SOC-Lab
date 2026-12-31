# Splunk SIEM SOC Lab

A practical home SOC lab built using Splunk Enterprise to monitor Windows and Linux endpoints, investigate security events, and demonstrate Tier-1 SOC analyst workflows.

## Project Status

**Current Stage:** Initial SIEM deployment and endpoint monitoring completed.

**Next Stage:** Security scenario execution, investigation, and evidence documentation.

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
### Scenario 01: Windows Authentication Monitoring
- Monitor successful and failed Windows logon events.
- Analyse Windows Security Event IDs 4624 and 4625.
- Investigate authentication activity using Splunk searches.
- Distinguish normal authentication activity from suspicious events.

### Scenario 02: Linux Authentication Monitoring
- Monitor Linux authentication and system logs.
- Investigate sudo and su activity.
- Review authentication records for suspicious activity.

*Additional scenarios will be documented as the lab develops.*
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
- 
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
