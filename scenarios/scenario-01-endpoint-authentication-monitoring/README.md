# Scenario 01 — Endpoint Authentication Monitoring

**Project:** Splunk SIEM SOC Lab  
**Scenario:** 01  
**Status:** Investigation completed; GitHub evidence upload pending  
**Environment:** Windows 11 Client and Kali Linux  
**SIEM Platform:** Splunk Enterprise 10.6.1.1

---

## Scenario Objective

Detect repeated failed login attempts and investigate suspicious authentication activity across Windows and Linux endpoints using Splunk Enterprise.

The investigation focuses on Windows Security Event IDs 4624 and 4625, Linux SSH authentication failures, PAM authentication records, and account-related activity.

## Lab Environment

| Component | Details |
|---|---|
| SIEM Server | Windows 11 – Splunk Enterprise |
| Windows Endpoint | Windows 11 – `Windows-Client` |
| Linux Endpoint | Kali Linux – `kali` |
| Windows Endpoint IP | `192.168.1.60` |
| Kali Linux IP | `192.168.1.70` |
| Splunk Index | `main` |
| Windows Sourcetype | `WinEventLog:Security` |
| Linux Sourcetype | `linux_secure` |
| Log Forwarding | Splunk Universal Forwarder |

---

## 01 — THE PROBLEM

Authentication activity across Windows and Linux endpoints needs to be monitored to identify repeated failed login attempts and investigate potentially suspicious access patterns.

The objective was to establish centralized visibility into authentication events and investigate failed and successful login activity using Splunk.

## 02 — WHAT I BUILT

- Configured Windows Security Event monitoring through Splunk Universal Forwarder.
- Collected Windows Event ID 4624 (Successful Logon).
- Collected Windows Event ID 4625 (Failed Logon).
- Forwarded Kali Linux authentication logs using Splunk Universal Forwarder and rsyslog.
- Monitored Linux authentication activity through the `linux_secure` sourcetype.
- Developed SPL searches to identify failed authentication attempts, extract account and source IP information, and aggregate repeated failures.
- Used the existing Home SOC dashboard and interactive drilldowns to investigate security events.

### Windows Failed Login Investigation

```spl
index=main host="Windows-Client"
sourcetype="WinEventLog:Security"
EventCode=4625 earliest=-15m
| table _time host EventCode Account_Name Logon_Type Failure_Reason
| sort + _time
```

### Windows Repeated Failed Login Analysis

```spl
index=main host="Windows-Client"
sourcetype="WinEventLog:Security"
EventCode=4625 earliest=-15m
| stats count AS Failed_Attempts
        min(_time) AS First_Attempt
        max(_time) AS Last_Attempt
        values(Account_Name) AS Accounts
        values(Logon_Type) AS Logon_Types
        values(Failure_Reason) AS Failure_Reasons
        by host
| convert ctime(First_Attempt) ctime(Last_Attempt)
| table host Accounts Failed_Attempts First_Attempt Last_Attempt Logon_Types Failure_Reasons
```

### Linux Failed SSH Authentication Analysis

```spl
index=main host="kali"
sourcetype="linux_secure"
"Failed password" earliest=-15m
| rex field=_raw "Failed password for (invalid user )?(?<Account>\\S+) from (?<Source_IP>\\S+) port (?<Source_Port>\\d+)"
| table _time Account Source_IP Source_Port _raw
| sort + _time
```

## 03 — WHAT I FOUND

### Windows Authentication Findings

A controlled failed interactive login was generated against the `admin` account on `Windows-Client`.

- Event ID: `4625`
- Account: `admin`
- Logon Type: `2` (Interactive)
- Failure reason: Unknown user name or bad password
- Sub-status: `0xC000006A` (Incorrect password)

A successful interactive authentication was also verified through Event ID `4624`.

### Windows Repeated Failed Login Findings

Three controlled failed login attempts were generated and detected by Splunk.

| Field | Observed Result |
|---|---|
| Endpoint | `Windows-Client` |
| Account | `admin` |
| Event ID | `4625` |
| Failed Attempts | 3 |
| Logon Type | 2 |
| First Attempt | 13:30:36.482 |
| Last Attempt | 13:30:41.882 |
| Failure Reason | Unknown user name or bad password |

The three attempts occurred within approximately **5.4 seconds**.

### Linux Authentication Findings

Kali Linux authentication logs were successfully collected and investigated through Splunk.

The investigation identified:

- Failed SSH password authentication.
- PAM authentication failure records.
- Sudo activity.
- Account-related authentication information.

### Linux Repeated SSH Authentication Findings

Three controlled SSH authentication failures were generated from `Windows-Client` against the Kali Linux endpoint.

| Field | Observed Result |
|---|---|
| Endpoint | `kali` |
| Account | `hari` |
| Source IP | `192.168.1.60` |
| Source Port | `60184` |
| Service | SSH |
| Failed Attempts | 3 |

The observed timestamps were:

- 13:40:13.937
- 13:40:18.403
- 13:40:22.813

The three attempts occurred within approximately **8.9 seconds**.

### Investigation Summary

The scenario demonstrated repeated failed authentication detection across both Windows and Linux endpoints. Three controlled failed Windows logins and three controlled failed SSH logins were identified and investigated.

These controlled tests demonstrate repeated authentication failure detection. They are not evidence of an actual brute-force attack or malicious compromise.

## 04 — WHAT BROKE AND HOW I FIXED IT

- Historical Windows events retained the previous hostname `DESKTOP-69UQHJ2` after the endpoint was renamed.
- Distinguished historical records from newly generated events under `Windows-Client` using hostname-specific SPL searches.
- Verified that failed authentication events were collected from the current Windows endpoint.
- Used raw Linux authentication messages to distinguish failed SSH authentication from routine sudo activity.
- Used SPL field extraction to identify Linux account names, source addresses and source ports.
- Verified repeated failed authentication through timestamp and event-count aggregation.

## 05 — WHAT I'D DO NEXT

- Establish a defensible threshold for repeated failed authentication attempts.
- Develop Splunk alerts for repeated failed login activity.
- Investigate unusual authentication patterns across multiple endpoints.
- Correlate authentication events by account, source address, endpoint and timestamp.
- Expand investigation with additional endpoint evidence when suspicious activity is identified.

---

## Evidence and Screenshots

The following screenshots document the investigation and verified results. Place these files in this scenario's `evidence/` directory.

| Evidence | Description |
|---|---|
| [23 – Windows Failed Login](evidence/23-windows-client-failed-login-event.png) | Windows Security Event ID 4625 |
| [24 – Windows Successful Login](evidence/24-windows-client-successful-login-event.png) | Windows Security Event ID 4624 |
| [25 – Kali Authentication Monitoring](evidence/25-kali-linux-authentication-monitoring.png) | Kali authentication and sudo activity |
| [26 – Windows Repeated Failed Logins](evidence/26-windows-client-repeated-failed-logins.png) | Three controlled Windows failed login events |
| [27 – Kali Repeated Failed SSH Attempts](evidence/27-kali-repeated-failed-ssh-attempts.png) | Three controlled SSH authentication failures |

---

**Scenario 01 Result:** Demonstrated centralized Windows and Linux authentication monitoring, repeated failed-login detection, and account-level investigation using Splunk Enterprise.
