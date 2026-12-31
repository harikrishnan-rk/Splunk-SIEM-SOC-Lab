# Splunk SIEM SOC Lab

A practical home SOC lab built using Splunk Enterprise to monitor Windows and Linux endpoints, investigate security events, and demonstrate Tier-1 SOC analyst workflows.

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
## Technologies Used
- **SIEM:** Splunk Enterprise 10.6.1.1
- **Log Collection:** Splunk Universal Forwarder 10.9.0.3
- **Virtualization:** VMware Workstation Pro
- **Operating Systems:** Windows 11 and Kali Linux
- **Log Forwarding:** TCP 9997
- **Search and Analysis:** Splunk Search Processing Language (SPL)
## Lab Setup

## Security Monitoring Scenarios

## Dashboards and Evidence

## Key Learnings
