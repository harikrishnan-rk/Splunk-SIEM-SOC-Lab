# Scenario 02 — Suspicious Process and Command Execution

**Project:** Splunk SIEM SOC Lab  
**Scenario:** 02 — Suspicious Process and Command Execution  
**Status:** Completed  
**SIEM:** Splunk Enterprise 10.6.1.1

## 01 — THE PROBLEM

Authentication monitoring tells us who attempted to access a system, but it does not explain what happened after access.

For this scenario, I focused on monitoring process creation and command execution across Windows and Linux endpoints.

The investigation aimed to identify how PowerShell commands, process creation events, execution-policy bypass activity, and Linux sudo commands could be monitored and investigated through Splunk.

## 02 — WHAT I BUILT

I configured and used Windows and Linux event monitoring to investigate command and process execution activity.

**Windows monitoring:**
- Enabled and monitored PowerShell Script Block Logging.
- Collected PowerShell Operational logs using Event ID **4104**.
- Monitored Windows process creation using Security Event ID **4688**.
- Investigated PowerShell commands and execution-policy bypass activity.
- Examined process command-line information and parent-child process relationships.

**Linux monitoring:**
- Used Kali Linux authentication and security logs.
- Investigated sudo command execution records.
- Examined command details, execution context, and privileged activity.

**Splunk investigation:**
- Used SPL searches to filter Event IDs 4104 and 4688.
- Searched for specific PowerShell test markers and commands.
- Reviewed raw event data and correlated process execution evidence.
- Investigated Linux sudo records from the `linux_secure` sourcetype.

## 03 — WHAT I FOUND

The controlled tests generated observable execution events in Splunk.

**Windows findings:**
- Event ID 4104 captured PowerShell Script Block Logging activity.
- A controlled `whoami.exe` execution was visible in PowerShell script-block evidence.
- Event ID 4688 recorded PowerShell process creation, including command-line information.
- The execution-policy bypass test was visible in both process creation and PowerShell script-block evidence.
- Parent process information was available for process investigation.

**Linux findings:**
- Kali Linux sudo activity was collected and searchable in Splunk.
- The logs showed commands executed with elevated privileges, including `/usr/bin/id` and SSH service management commands.
- Sudo session opening and closing events provided additional execution context.

These results demonstrate that process and command execution activity can be investigated across Windows and Linux endpoints.

The controlled tests were performed in the home lab. The presence of an execution-policy bypass or privileged command does not, by itself, establish malicious activity.

## 04 — WHAT BROKE AND HOW I FIXED IT

During the investigation, I focused on validating that the relevant Windows and Linux execution events were reaching Splunk and could be searched correctly.

I used targeted searches against the relevant hosts and sourcetypes, then inspected the raw events to verify the recorded commands and process information.

I also compared PowerShell Event ID 4104 with Windows process creation Event ID 4688 to understand how script content and process execution evidence complement each other.

## 05 — WHAT I'D DO NEXT

- Develop SPL searches to identify unusual PowerShell execution patterns.
- Build detection logic for suspicious command-line arguments and execution-policy bypass activity.
- Correlate parent and child process information to identify unusual execution chains.
- Monitor privileged Linux commands and identify unexpected sudo activity.
- Develop dashboards to summarize process creation and command execution activity.
- Investigate how execution events can be correlated with authentication and other endpoint telemetry.

---

## Evidence

### Windows PowerShell Script Block Logging

![PowerShell ScriptBlock test](evidence/01-windows-powershell-scriptblock-test.webp)

![PowerShell whoami execution](evidence/02-windows-powershell-whoami-scriptblock.webp)

### Windows Process Creation and Execution Investigation

![Windows process parent child correlation](evidence/03-windows-process-parent-child-correlation.webp)

![PowerShell execution policy bypass](evidence/04-windows-powershell-executionpolicy-bypass.webp)

![PowerShell bypass ScriptBlock evidence](evidence/05-windows-powershell-bypass-scriptblock.webp)

### Linux Sudo Command Execution

![Kali Linux sudo command execution](evidence/06-kali-linux-sudo-command-execution.webp)

---

**Scenario 02 completed:** Windows and Linux process and command execution monitoring investigated using Splunk Enterprise.
