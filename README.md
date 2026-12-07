# Splunk SOC Monitoring Lab

## Project Overview

This project demonstrates my practical learning journey as a Cybersecurity student working towards becoming a Security Operations Center (SOC) Analyst.

I am using Splunk Enterprise and Windows Server 2022 to collect, monitor, and investigate Windows Security Event Logs.

## Project Objectives

- Configure Splunk Enterprise.
- Collect Windows Security Event Logs.
- Understand successful and failed login events.
- Investigate suspicious authentication activities.
- Create a basic SOC monitoring dashboard.

## Lab Environment

- **SIEM Tool:** Splunk Enterprise
- **Operating System:** Windows Server 2022
- **Virtualization:** Oracle VirtualBox
- **Security Log Source:** Windows Security Event Log

## Practical Exercises

### Exercise 1: Windows Security Log Collection

Configured Splunk to collect Windows Security Event Logs.

- Selected the Security log.
- Configured the index as `default`.
- Saved the input configuration successfully.

### Exercise 2: Windows Login Event Investigation

Identified and searched for Windows authentication events.

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

Initial searches returned 325 successful logon events and 2 failed logon events.

## Screenshots

### Windows Security Log Configuration

This screenshot shows the Security event log selected in Splunk for collection.

![Windows Security Log Configuration](screenshots/windows-security-log-configuration.png)

### Exercise 2: Successful Login Investigation

I used Splunk to investigate successful Windows login activities using Event ID 4624.

**Search Query:**
```spl
index=* EventCode=4624 Logon_Type=2
```

**Findings:**
- Total interactive login events found: 31.
- Event ID: 4624 (Successful Logon).
- Logon Type: 2 (Interactive Logon).
- Account identified: Administrator.

This exercise helped me understand how to use Splunk to investigate successful login activities and identify the accounts involved.

**Screenshots:**

**Interactive Login Search Results**

![Interactive Login Results](screenshots/interactive-logins-results.png)

**Interactive Login Event Details**

![Interactive Login Details](screenshots/interactive-logins-details.png)

## Exercise 3: Failed Login Investigation

I used Splunk to investigate failed Windows login attempts using Event ID 4625.

**Search Query:**
`index=* EventCode=4625`

**Findings:**
- Total failed login events found: 2.
- Event ID: 4625 (Failed Logon).
- Account names observed: Administrator and WIN-PD1LKQ4DV9D$.
- Logon Type: 2 (Interactive Logon).
- Failure Reason: Unknown user name or bad password.
- Computer Name: WIN-PD1LKQ4DV9D.

**Analysis:**

The investigation identified two failed login events. Both events recorded the failure reason as an unknown username or incorrect password. This exercise helped me understand how to use Splunk to investigate unsuccessful authentication attempts and examine Windows Security Event Logs.

**Screenshots:**

### Failed Login Search Results

![Failed Login Results](screenshots/failed-login-results.png)

### Failed Login Event Details

![Failed Login Details](screenshots/failed-login-details.png)

## Exercise 4: Windows Logoff Event Investigation

I used Splunk to investigate Windows logoff activities using Event ID 4634.

**Search Query:**
`index=* EventCode=4634`

**Findings:**
- Total logoff events found: 1.
- Event ID: 4634 (Logoff).
- Account Name: UMFD-0.
- Logon Type: 2 (Interactive Logon).
- Computer Name: WIN-PD1LKQ4DV9D.

**Analysis:**

The investigation identified one logoff event. The event recorded the end of a logon session associated with UMFD-0. This exercise helped me understand how Windows records session termination and how Splunk can be used to monitor user session activities.

**Screenshots:**

### Logoff Events Search Results

![Logoff Events Results](screenshots/logoff-events-results.png)

### Logoff Event Details

![Logoff Event Details](screenshots/logoff-event-details.png)

## Exercise 5: Windows User Account Creation Monitoring

I used Splunk to investigate Windows user account creation activities using Event ID 4720.

**Search Query:**
`index=* EventCode=4720`

**Findings:**
- Total user account creation events found: 1.
- Event ID: 4720 (A user account was created).
- New Account: WDAGUtilityAccount.
- Account Domain: MINWINPC.
- Subject Account: MINWINPC$.
- Computer Name: WIN-PD1LKQ4DV9D.
- Event Status: Audit Success.
- The newly created account was disabled.

**Analysis:**

The investigation identified a Windows account creation event involving WDAGUtilityAccount, a Windows-managed account associated with Windows Defender Application Guard. The event recorded the Local System security identifier as the subject and indicated that the new account was disabled. This exercise helped me understand how to monitor account creation activities using Windows Security Event Logs and Splunk.

**Screenshots:**

### User Account Creation Search Results

![User Creation Results](screenshots/user-creation-results.png)

### User Account Creation Event Details

![User Creation Details](screenshots/user-creation-details.png)

## Exercise 6: Explicit Credentials Logon Investigation

### Objective
Investigate Windows Security Event ID 4648 to understand when a process attempts to log on using explicitly supplied account credentials.

### Splunk Search Query
```spl
index=* EventCode=4648
```

### Findings
- Total events found: 27
- Event ID: 4648
- Subject account: `WIN-PD1LKQ4DV9D$`
- Account whose credentials were used: `Administrator`
- Account domain: `WIN-PD1LKQ4DV9D`
- Target server: `localhost`
- Process name: `C:\Windows\System32\svchost.exe`
- Network address: `127.0.0.1`
- Audit result: Audit Success

### Analysis
Event ID 4648 records an attempt to log on using explicitly supplied credentials. In the event inspected, the computer account initiated the activity using Administrator credentials, targeting localhost through the Windows `svchost.exe` process.

This activity can occur during legitimate Windows operations, such as scheduled tasks or processes that explicitly use another account's credentials. The event should be investigated in context rather than automatically treated as malicious.

### Screenshots

![Explicit Credentials Search Results](screenshots/explicit-credentials-results.png)

![Explicit Credentials Event Details](screenshots/explicit-credentials-event-details.png)

## Exercise 7: Windows Account Lockout Investigation

### Objective
Investigate Windows Security Event ID 4740 to identify accounts that have been locked out after repeated unsuccessful login attempts.

### Account Lockout Policy
For this controlled lab exercise, I configured the following policy:

- Account lockout threshold: 3 invalid logon attempts.
- Account lockout duration: 30 minutes.
- Test account: SOC-TestUser.

### Splunk Search Query
```spl
index=* EventCode=4740
```

### Findings
- Total events found: 1
- Event ID: 4740
- Locked account: SOC-TestUser
- Computer name: WIN-PD1LKQ4DV9D
- Caller computer name: WIN-PD1LKQ4DV9D
- Account domain: WORKGROUP
- Audit result: Audit Success
- Account SID: S-1-5-21-507547787-3138642509-1264365116-1001

### Analysis
The investigation confirmed that Windows recorded an account lockout event for SOC-TestUser after repeated unsuccessful login attempts.

Event ID 4740 helped identify the affected account and the computer associated with the lockout.

This exercise demonstrates how a SOC Analyst can monitor account lockouts and investigate possible repeated failed login attempts.

### Screenshots

![Account Lockout Search Results](screenshots/account-lockout-results.png)

![Account Lockout Event Details](screenshots/account-lockout-event-details.png)

## Exercise 8: Windows Password Reset Investigation

### Objective
Investigate Windows Security Event ID 4724 to identify password reset activity and determine which account performed the reset and which account was affected.

### Splunk Search Query
```spl
index=* EventCode=4724
```

### Findings
- Total events found: 2
- Event ID: 4724
- Subject account: Administrator
- Target account: SOC-TestUser
- Computer name: WIN-PD1LKQ4DV9D
- Account domain: WIN-PD1LKQ4DV9D
- Audit result: Audit Success

### Analysis
The investigation identified a password reset event involving the SOC-TestUser account.

The Administrator account performed the reset through Windows Computer Management. Event ID 4724 records an attempt to reset another account's password.

This activity was expected in the lab because I deliberately reset the password of my dedicated test account. Monitoring these events helps SOC Analysts identify and investigate unexpected password reset activity.

### Screenshots

![Password Reset Search Results](screenshots/password-reset-results.png)

![Password Reset Event Details](screenshots/password-reset-event-details.png)

## Exercise 9: Privileged Account Activity Investigation

### Objective
Investigate Windows Security Event ID 4672 to identify accounts assigned special privileges during logon.

### Splunk Search Query
```spl
index=* EventCode=4672
```

### Findings
- Total events found: 192
- Event ID: 4672
- Account name: SYSTEM
- Account domain: NT AUTHORITY
- Computer name: WIN-PD1LKQ4DV9D
- Security ID: S-1-5-18
- Logon ID: 0x3E7
- Audit result: Audit Success

### Privileges Observed
The inspected event included:
- SeBackupPrivilege
- SeRestorePrivilege
- SeDebugPrivilege
- SeTakeOwnershipPrivilege
- SeLoadDriverPrivilege
- SeSecurityPrivilege

### Analysis
The investigation identified a privileged logon event associated with the built-in Windows SYSTEM account.

SYSTEM is a highly privileged Windows account used by the operating system to perform system-level operations. The event shows that special privileges were assigned during the logon.

This activity can be expected during normal Windows operations. SOC Analysts should monitor privileged logon events and investigate unexpected accounts or unusual activity.

### Screenshots

![Privileged Logon Search Results](screenshots/privileged-logon-results.png)

![Privileged Logon Event Details](screenshots/privileged-logon-event-details.png)

## Exercise 10: Splunk SOC Monitoring Dashboard

### Objective
Build a Splunk dashboard to monitor Windows Security events and provide a simple overview of authentication activities and account lockouts.

### Dashboard Panels

The dashboard contains three monitoring panels:

1. **Successful Logins (Event ID 4624):** Monitors successful Windows logon events.
2. **Failed Logins (Event ID 4625):** Monitors failed Windows logon attempts.
3. **Account Lockouts (Event ID 4740):** Monitors Windows user account lockout events.

### SPL Queries

**Successful Logins**
```spl
index=main sourcetype="WinEventLog:Security" EventCode=4624
| stats count
```

**Failed Logins**
```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625
| stats count
```

**Account Lockouts**
```spl
index=main sourcetype="WinEventLog:Security" EventCode=4740
| stats count
```

### Screenshots

**SOC Dashboard Overview**

![SOC Dashboard Overview](screenshots/soc-dashboard-overview.png)

**Account Lockout SPL Query**

![Account Lockout SPL Query](screenshots/account-lockout-spl-query.png)

### Learning Outcomes

- Created a SOC monitoring dashboard using Splunk Dashboard Studio.
- Built searches using Splunk Search Processing Language (SPL).
- Monitored successful and failed logins.
- Monitored Windows account lockout events.
- Learned how to use Windows Security logs for basic security monitoring.

## Learning Outcomes

Through this project, I am developing practical skills in:

- SIEM monitoring using Splunk.
- Windows Security Event Log analysis.
- Authentication event investigation.
- Basic security monitoring and incident detection.

## Author

**Mycolee SecureTech**

Cybersecurity Student | SOC Analyst in Training
