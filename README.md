# SSH Authentication Investigation Lab

## Overview

This project documents a hands-on Linux security investigation focused on analyzing SSH authentication activity using system logs.

The investigation involved examining failed and successful SSH login attempts, identifying the source of the authentication activity, analyzing the sequence of events, and assessing whether the observed activity represented a potential brute-force attack or legitimate administrative activity.

## Objective

The objective of this investigation was to analyze SSH authentication events on a Linux system and determine whether repeated failed login attempts indicated suspicious or potentially malicious activity.

The investigation was designed to practice:

- Analyzing Linux authentication logs
- Identifying failed and successful SSH login attempts
- Extracting timestamps and source IP addresses
- Determining the sequence of authentication events
- Assessing potential brute-force activity
- Documenting findings from a SOC analyst perspective

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Authentication Service | OpenSSH |
| Log Source | `/var/log/auth.log` |
| Investigation Tools | `journalctl`, `grep`, `cat` |
| Network Protocol | SSH |
| Default SSH Port | 22 |
| Investigation Focus | Failed and successful SSH authentication attempts |

## Initial Log Collection

The first stage of the investigation involved reviewing recent system authentication events.

The following command was used to view recent SSH-related authentication activity:

```bash
sudo journalctl -n 20

```

The authentication logs were then filtered to identify SSH login activity:

```bash
sudo journalctl -u ssh

```

Additional filtering was performed to identify successful and failed authentication attempts:

```bash
sudo grep "Accepted" /var/log/auth.log

sudo grep "Failed" /var/log/auth.log

```

These commands provided the initial evidence needed to establish a timeline of SSH authentication activity and identify repeated failed login attempts followed by successful authentication.

## Authentication Findings

The investigation identified multiple failed SSH authentication attempts from the same source IP address, followed by a successful SSH login.

The observed activity included:

- Multiple failed SSH authentication attempts
- A successful SSH authentication attempt
- Repeated authentication activity from the same source IP address
- A successful login occurring after the failed attempts

The repeated failed attempts were considered suspicious because multiple authentication failures occurred before a successful login.

The activity was therefore assessed as a **confirmed brute-force attack** within the scope of this lab.

### Observed Authentication Pattern

| Event | Observation |
|---|---|
| Failed Attempts | 6 |
| Successful Attempts | 1 |
| Protocol | SSH |
| Destination Port | 22 |
| Activity Pattern | Multiple failures followed by successful authentication |
| Assessment | Confirmed brute-force attack |

The successful authentication did not automatically indicate that the activity was legitimate. Instead, the sequence of repeated failed attempts followed by a successful login increased the likelihood that the account credentials had been targeted.

From a SOC analyst perspective, the authentication events should therefore be investigated further rather than treating the successful login as proof of legitimate activity.

## Timeline Analysis

The authentication events were analyzed chronologically to determine the sequence of activity.

The observed pattern was:

1. Multiple SSH authentication attempts failed.
2. The failed attempts originated from the same source IP address.
3. The repeated failures occurred before a successful authentication.
4. A successful SSH login was subsequently recorded.
5. The sequence was assessed as consistent with a brute-force authentication pattern.

### Investigation Timeline

| Sequence | Event | Significance |
|---|---|---|
| 1 | Failed SSH authentication | Initial unsuccessful login attempt |
| 2 | Failed SSH authentication | Repeated authentication failure |
| 3 | Failed SSH authentication | Continued login attempts |
| 4 | Failed SSH authentication | Increasingly suspicious pattern |
| 5 | Failed SSH authentication | Repeated failure continues |
| 6 | Failed SSH authentication | Sixth failed attempt |
| 7 | Successful SSH authentication | Successful login following repeated failures |

The chronological relationship between the failed and successful authentication events was important to the investigation. Rather than analyzing individual events in isolation, the events were evaluated as a sequence to identify the overall authentication pattern.

## SOC Investigation and Response

Based on the observed authentication pattern, the incident should be investigated using a structured SOC workflow.

### Investigation Actions

The following actions would be appropriate:

1. Verify the successful login and determine whether it was authorized.
2. Identify the source IP address associated with the failed and successful authentication attempts.
3. Review additional authentication and system logs around the time of the activity.
4. Determine which account was targeted.
5. Check whether the successful login resulted in any suspicious system activity.
6. Review command history and other relevant host activity where appropriate.

### Recommended Response

If the successful authentication is determined to be unauthorized, the following containment and remediation actions should be considered:

- Reset the affected account credentials.
- Enable multi-factor authentication where supported.
- Restrict or block the suspicious source IP address where appropriate.
- Review active sessions and terminate unauthorized sessions.
- Increase monitoring for additional authentication attempts.
- Review the host for signs of post-authentication activity.

The response should be based on verified evidence and the organization's incident-response procedures rather than assuming that every failed authentication attempt represents malicious activity.

## Lessons Learned

This investigation demonstrated several important principles of SOC and Linux security monitoring:

- Authentication logs provide valuable evidence for detecting suspicious login activity.
- Multiple failed authentication attempts can indicate password guessing or brute-force activity.
- A successful login following repeated failures should be investigated rather than automatically considered legitimate.
- Correlating events chronologically provides more context than analyzing individual log entries.
- Source IP addresses, timestamps, usernames, authentication status, and service information are important indicators during an authentication investigation.
- Detection decisions should be based on evidence and context rather than a single log event.
- Proper documentation is important for communicating findings and supporting incident-response activities.

The investigation also reinforced the importance of combining technical log analysis with security judgment when determining the significance of an authentication event.

## Conclusion

This investigation successfully demonstrated how SSH authentication logs can be used to identify and analyze suspicious login activity.

The analysis revealed six failed SSH authentication attempts followed by a successful login. The sequence of events was consistent with a brute-force authentication pattern and warranted further investigation.

The investigation also demonstrated the importance of validating individual alerts through additional context, analyzing events chronologically, and documenting evidence before making a security assessment.

This lab strengthened practical skills in Linux log analysis, SSH security monitoring, incident investigation, and SOC-style security assessment.
