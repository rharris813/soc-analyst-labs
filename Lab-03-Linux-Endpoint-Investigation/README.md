# Lab 03: Linux Endpoint Log Investigation

## Overview

This lab focused on investigating Linux system and authentication logs using Kali Linux and the systemd journal.

The objective was to identify authentication failures, investigate sudo activity, examine privileged sessions, and determine whether observed activity appeared suspicious.

## Tools Used

- Kali Linux 2026.4
- Linux Terminal
- systemd journal (`journalctl`)
- grep
- wc

## Investigation 1: Locating Authentication Logs

Initially checked for the traditional authentication log:

```bash
ls -l /var/log/auth.log
```

**Finding:** The file did not exist on this Kali installation.

Used the systemd journal as an alternative:

```bash
sudo journalctl -n 20
```

**Finding:** Successfully retrieved system log entries containing systemd events.

## Investigation 2: Sudo Activity

Executed:

```bash
sudo journalctl | grep -i sudo
```

**Findings:**
- More than 50 sudo-related log entries.
- Machine hostname appeared in the log entries.
- Sudo process identifiers (PIDs) were visible.
- PAM authentication and session activity were recorded.

**Analysis:**

Sudo allows authorized users to execute commands with elevated privileges. Monitoring sudo activity helps security analysts investigate potential privilege escalation and unauthorized administrative access.

## Investigation 3: Authentication Activity

Executed:

```bash
sudo journalctl | grep -iE 'authentication failure|incorrect password|sudo.*session opened|sudo.*authentication'
```

**Findings:**
- Multiple sudo session openings.
- Authentication failures were present.
- Fewer authentication failures compared with successful session activity.

**Analysis:**

Authentication failures can result from ordinary password mistakes or potentially unauthorized access attempts. Additional investigation is necessary to understand the circumstances surrounding each event.

## Investigation 4: Counting Authentication Failures

Executed:

```bash
sudo journalctl | grep -iE 'authentication failure|incorrect password' | wc -l
```

**Finding:**
- 4 matching authentication failure log lines.

**Analysis:**

The relatively low number of failures did not indicate an obvious brute-force attack. However, authentication failures must be evaluated alongside timestamps, account activity, and surrounding events.

## Investigation 5: Reviewing Authentication Failure Timestamps

Executed:

```bash
sudo journalctl | grep -iE 'authentication failure|incorrect password'
```

**Findings:**
- Four matching failure entries.
- Two occurred on the same day.
- The remaining two occurred on different days.
- The entries involved the same user.
- No suspicious surrounding activity was identified.

**Analysis:**

The distribution of failures across different days was more consistent with occasional user error than a concentrated password-guessing attempt. This pattern alone does not rule out unauthorized activity.

## Investigation 6: Successful Sudo Session Activity

Executed:

```bash
sudo journalctl | grep -i 'sudo:session.*session opened'
```

**Findings:**
- 64 sudo session openings.
- Sessions appeared throughout the system's history.
- No unexpected activity was identified during the review.

**Analysis:**

Sudo session openings indicate privileged session activity. Routine administrative tasks, software updates, and system maintenance can generate these events.

The observed activity appeared consistent with ordinary system administration.

## Final SOC Analyst Assessment

**Authentication failures:** 4

**Sudo session openings:** 64

**Final classification:** Normal-looking administrative activity.

The investigation identified a small number of authentication failures and multiple sudo session openings distributed throughout the system's history.

No obvious suspicious activity was identified in the reviewed logs.

However, this assessment is limited to the events examined. Additional endpoint monitoring and correlation with other security logs would be necessary to confidently rule out compromise.

### Recommended SOC Response to Potential Brute-Force Activity

If a system experienced 50 failed authentication attempts within five minutes, recommended actions would include:

1. Investigate the source and frequency of the attempts.
2. Identify affected user accounts.
3. Check whether any authentication attempts succeeded.
4. Review endpoint and authentication logs for related activity.
5. Assess potential impact and follow incident-response procedures.
6. Document findings and escalate to the appropriate security team.
7. Monitor for continued suspicious activity.

## Skills Demonstrated

- Linux system log investigation
- Authentication log analysis
- Sudo and privilege monitoring
- systemd journal investigation
- Linux command-line operations
- Log filtering with grep
- Counting log events with wc
- Authentication failure analysis
- Basic incident assessment
- Security event documentation

## Key Takeaway

This lab demonstrated how Linux system logs can be used to investigate authentication activity and privileged access.

A key lesson was that individual security events must be evaluated in context. A failed login does not automatically indicate an attack, and a successful sudo session does not automatically indicate suspicious activity.

**Lab Status:** Completed
