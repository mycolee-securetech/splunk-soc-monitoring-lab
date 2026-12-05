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

## Learning Outcomes

Through this project, I am developing practical skills in:

- SIEM monitoring using Splunk.
- Windows Security Event Log analysis.
- Authentication event investigation.
- Basic security monitoring and incident detection.

## Author

**Mycolee SecureTech**

Cybersecurity Student | SOC Analyst in Training
