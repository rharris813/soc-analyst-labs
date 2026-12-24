# Lab 1: SOC Analyst – Authentication Log Investigation

## Overview
This lab involved investigating authentication logs using Splunk to identify suspicious login activity and potential brute-force attacks.

**Platform:** Splunk Cloud  
**Category:** Security Operations Center (SOC)  
**Skill Level:** Beginner  
**Focus:** Authentication Monitoring and Log Analysis

## Objectives
- Navigate Splunk Search & Reporting.
- Search and filter authentication logs using SPL.
- Identify failed and successful login attempts.
- Investigate suspicious source IP addresses.
- Identify potential brute-force activity.
- Document findings and recommend incident response actions.

## Environment
- SIEM: Splunk Cloud
- Index: `main`
- Sourcetype: `soc_auth_lab`
- Dataset: `authentication.log`

## Investigation 1: Authentication Overview

Identified the following:

| Finding | Result |
|---|---:|
| Total authentication events | 15 |
| Failed login attempts | 8 |
| IP with most failed attempts | 203.0.113.77 |
| Most frequently targeted account | admin |

## Investigation 2: Successful Authentication

Identified successful authentication involving:
- James – 192.0.2.25
- Maria – 192.0.2.45
- admin – 192.0.2.25
- admin – 203.0.113.77

## Investigation 3: Admin Account Investigation

| Metric | Result |
|---|---:|
| Total admin attempts | 8 |
| Failed attempts | 6 |
| Successful attempts | 2 |

### IP Address Breakdown

| Source IP | Failed | Successful |
|---|---:|---:|
| 203.0.113.77 | 6 | 1 |
| 192.0.2.25 | 0 | 1 |

## SPL Queries Used

### 1. Authentication events by IP and user

```spl
index=main sourcetype=soc_auth_lab
| stats count by user src_ip
| sort - count
```

### 2. Successful authentication events

```spl
index=main sourcetype=soc_auth_lab status="success"
| table _time user src_ip status
| sort _time
```

### 3. Admin account investigation

```spl
index=main sourcetype=soc_auth_lab user="admin"
| table _time user src_ip status
| sort _time
```

### 4. Admin authentication by IP and status

```spl
index=main sourcetype=soc_auth_lab user="admin"
| stats count by src_ip status
| sort src_ip
```

## Key Finding

Source IP `203.0.113.77` generated six failed login attempts against the admin account before successfully authenticating once.

This activity is consistent with a possible brute-force attack and warrants further investigation.

## Recommended SOC Response

1. Escalate suspicious authentication activity.
2. Verify whether the successful login was authorized.
3. Review subsequent account activity.
4. Investigate the source IP and related network activity.
5. Preserve relevant authentication logs.
6. Follow containment procedures if compromise is confirmed.

## Skills Demonstrated

- Splunk Search & Reporting
- Search Processing Language (SPL)
- Authentication Log Analysis
- Failed Login Investigation
- Successful Login Monitoring
- Source IP Investigation
- Brute-Force Detection
- Incident Documentation

## Lessons Learned

I learned how to investigate authentication events using Splunk, identify suspicious login patterns, correlate failed and successful authentication attempts, and document potential security incidents.

## Important Dataset Note

This was a simulated training investigation. The IP addresses used belong to reserved documentation ranges and do not identify actual attacking systems.

**Lab Status:** Completed
