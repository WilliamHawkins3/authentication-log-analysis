# Authentication Log Analysis & Incident Investigation

**Cybersecurity Homelab | Project 01**

![Platform](https://img.shields.io/badge/Platform-macOS-black)
![Tools](https://img.shields.io/badge/Tools-Zsh%20%7C%20AWK%20%7C%20Grep-blue)
![Category](https://img.shields.io/badge/Category-Blue%20Team-blue)
![Data](https://img.shields.io/badge/Data-Synthetic-green)

## Executive Summary

Analyzed 25 synthetic authentication events and identified
two suspicious source IP addresses responsible for 85.71%
of all failed login attempts.

The investigation identified eight consecutive administrator
login failures followed by successful authentication within
24 seconds, alongside a separate pattern consistent with
potential password spraying.

The investigation produced three evidence files, a formal
incident report and recommendations for strengthening
authentication and privileged access controls.

**Investigation outcome:** Suspected privileged account
compromise requiring further investigation.

## Project Overview

This project simulates a cybersecurity investigation
involving suspicious authentication activity within
a fictional corporate environment.

The investigation focuses on identifying abnormal
login patterns, evaluating potential account compromise,
preserving evidence and recommending security controls.

## Investigation Question

Do repeated authentication failures indicate potential
malicious activity, and did any suspicious source
successfully authenticate?

## Objectives

- Analyze authentication logs using command-line tools.
- Identify suspicious authentication patterns.
- Investigate potential privileged account compromise.
- Distinguish potential threats from false positives.
- Preserve and organize investigation evidence.
- Develop incident response recommendations.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | macOS |
| Architecture | Apple Silicon ARM64 |
| Shell | Zsh |
| Analysis Tools | grep, awk, sort, uniq, wc |
| Documentation | Markdown |
| Dataset | Synthetic authentication logs |
| Total Events | 25 |

## Investigation Results

| Metric | Result |
|---|---:|
| Total Authentication Events | 25 |
| Successful Logins | 11 |
| Failed Logins | 14 |
| Authentication Failure Rate | 56% |
| Suspicious Source IPs | 2 |
| Potentially Compromised Accounts | 1 |
| Time to Suspicious Successful Login | 24 seconds |

## Failed Authentication Distribution

| Source IP | Failed Attempts | Percentage |
|---|---:|---:|
| 203.0.113.45 | 8 | 57.14% |
| 198.51.100.23 | 4 | 28.57% |
| 192.168.1.12 | 1 | 7.14% |
| 192.168.1.11 | 1 | 7.14% |

## Incident Timeline

The following diagram illustrates the chronological
sequence of selected authentication events observed
on January 1, 2027.

```mermaid
flowchart TD
    A["08:10:33 - Internal admin login"] --> B["08:15:01 - First suspicious admin failure"]
    B --> C["08:15:22 - Eighth consecutive failure"]
    C --> D["08:15:25 - Successful admin login"]
    D --> E["08:30:11 - 08:30:23 - Four accounts targeted"]

    style A fill:#166534,color:#ffffff
    style B fill:#92400e,color:#ffffff
    style C fill:#92400e,color:#ffffff
    style D fill:#991b1b,color:#ffffff
    style E fill:#92400e,color:#ffffff
```

### Timeline Analysis

- Eight consecutive failed administrator login attempts
  occurred within 21 seconds.
- Successful authentication occurred three seconds
  after the final failed attempt.
- A separate source targeted four accounts within
  12 seconds approximately 15 minutes later.

The timeline represents chronological observations.
A relationship between the two suspicious sources
has not been established.

## Technical Analysis

### 1. Identify Failed Authentication Events

    grep "FAILED" logs/auth.log

Filtered authentication records to isolate unsuccessful
login attempts.

### 2. Quantify Authentication Failures

    grep -c "FAILED" logs/auth.log

Identified 14 unsuccessful authentication attempts.

### 3. Rank Source IP Addresses

    grep "FAILED" logs/auth.log | awk '{print $5}' | sort | uniq -c | sort -nr

Aggregated failed authentication events by source IP
and ranked them by frequency.

### 4. Correlate Suspicious Authentication Activity

    awk '$5 == "203.0.113.45" || $5 == "198.51.100.23"' logs/auth.log

Reviewed both successful and unsuccessful authentication
events associated with suspicious sources.

## Key Findings

### Suspected Brute-Force Activity

Eight consecutive authentication failures targeted
the administrator account at three-second intervals.

Successful authentication occurred 24 seconds after
the initial failed attempt from the same source.

### Suspected Password Spraying

A separate source attempted authentication against
four different accounts within 12 seconds.

No successful authentication from this source was
observed in the available dataset.

### Potential False Positives

Two individual authentication failures were followed
by successful logins from their respective internal
IP addresses.

These events may reflect legitimate password entry
errors and require additional context.

## MITRE ATT&CK Mapping

The following observed authentication patterns were
mapped to potential MITRE ATT&CK techniques associated
with Credential Access.

| Technique ID | Technique | Observed Evidence |
|---|---|---|
| [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Password Guessing | Eight consecutive administrator login failures at three-second intervals |
| [T1110.003](https://attack.mitre.org/techniques/T1110/003/) | Password Spraying | Four different accounts targeted by a single source within 12 seconds |

### Analyst Assessment

The observed activity is consistent with potential
credential-based attacks. Successful authentication
following repeated failures increases the priority
of the investigation.

The available authentication logs cannot establish
which passwords were attempted or confirm malicious
intent. Additional evidence is required to validate
these technique mappings.

## Security Recommendations

- Enforce phishing-resistant multi-factor authentication.
- Implement authentication rate limiting.
- Apply least privilege access controls.
- Implement privileged access management.
- Monitor suspicious authentication sequences.
- Conduct recurring user access reviews.

## Investigation Evidence

| File | Description |
|---|---|
| [Authentication Log](logs/auth.log) | Original synthetic dataset |
| [Failed Logins](evidence/failed_logins.txt) | Extracted authentication failures |
| [IP Summary](evidence/failed_login_summary.txt) | Ranked authentication failures |
| [Suspicious Activity](evidence/suspicious_ip_activity.txt) | Correlated authentication events |
| [Incident Report](reports/incident_report.md) | Detailed investigation and recommendations |

## Investigation Limitations

This project uses a simulated dataset for educational
purposes. The available logs do not establish whether
successful authentication was authorized.

Additional endpoint, identity provider, MFA and session
activity records would be necessary to confirm compromise.

## Skills Demonstrated

- Security Log Analysis
- Incident Investigation
- Identity and Access Management
- Authentication Monitoring
- Command-Line Data Analysis
- Evidence Preservation
- Risk Assessment
- Technical Documentation
- Security Control Recommendations

## Lessons Learned

This investigation reinforced the importance of
correlating timestamps, source addresses, account
privileges and authentication outcomes.

It also demonstrated the importance of distinguishing
suspicious activity from confirmed security incidents.

---

*This project was conducted in an authorized homelab
environment using entirely synthetic authentication data.*
