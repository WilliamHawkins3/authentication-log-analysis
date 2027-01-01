# Security Incident Report

## Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-2027-001 |
| Date | January 1, 2027 |
| Organization | Horizon Technologies (Fictional) |
| Classification | Suspected Account Compromise |
| Preliminary Severity | Critical |
| Status | Pending Further Investigation |
| Environment | Simulated Cybersecurity Homelab |

## Executive Summary

An investigation of 25 synthetic authentication events
identified 14 failed login attempts. Two suspicious IP
addresses accounted for 85.71% of all authentication
failures.

Eight consecutive failed login attempts targeting the
administrator account were followed by successful
authentication from the same IP address within 24 seconds
of the initial attempt.

The activity warrants immediate investigation due to
the potential impact of unauthorized privileged access.

## Investigation Methodology

- Reviewed authentication logs using macOS Terminal.
- Filtered failed authentication events using grep.
- Extracted source IP addresses using awk.
- Aggregated and ranked authentication failures.
- Correlated failed and successful authentication events.
- Preserved relevant evidence in separate text files.

## Incident Timeline

| Time | Activity |
|---|---|
| 08:10:33 | Successful admin login from 192.168.1.5 |
| 08:15:01 | First suspicious admin login failure |
| 08:15:22 | Eighth consecutive admin login failure |
| 08:15:25 | Successful admin authentication from 203.0.113.45 |
| 08:30:11 | Multi-account authentication failures begin |
| 08:30:23 | Fourth account targeted by 198.51.100.23 |

Times are recorded as shown in the source log.
The time zone was not specified.

## Key Findings

### Finding 1 - Suspected Brute-Force Activity

- Source IP: 203.0.113.45
- Target account: admin
- Failed attempts: 8
- Attempt interval: 3 seconds
- Successful authentication: Yes
- Elapsed time: 24 seconds
- Risk level: Critical (preliminary)

The consistent timing suggests potentially automated
authentication attempts followed by successful access.

### Finding 2 - Suspected Password Spraying

- Source IP: 198.51.100.23
- Accounts targeted: 4
- Failed attempts: 4
- Successful authentication observed: No
- Risk level: High (preliminary)

Multiple accounts were targeted within 12 seconds,
suggesting possible password spraying. The available
logs cannot establish whether the same password was used.

## Severity Justification

The incident was assigned a preliminary Critical severity
rating based on the following risk factors:

- Involvement of a privileged administrator account.
- Eight consecutive authentication failures.
- Consistent three-second intervals suggesting automation.
- Successful authentication following repeated failures.
- Potential exposure of sensitive organizational resources.

The preliminary severity reflects the potential business
impact of unauthorized administrative access.

Final severity remains subject to account owner
verification, additional telemetry and confirmation
of unauthorized activity.

## False-Positive Assessment

Two isolated authentication failures were identified
from internal IP addresses and subsequently followed
by successful authentication.

| Account | Source IP | Failed Login | Successful Login | Elapsed Time |
|---|---|---|---|---|
| mwilson | 192.168.1.12 | 08:05:21 | 08:05:49 | 28 seconds |
| agarcia | 192.168.1.11 | 08:25:31 | 08:26:02 | 31 seconds |

These events may represent legitimate password entry
errors based on their isolated occurrence and subsequent
successful authentication from the same source.

### Analyst Recommendation

Classify these events as lower priority pending
additional verification.

Review historical authentication patterns, device
information and account ownership before determining
whether the activity is benign.

Internal IP addresses alone do not establish that
authentication activity is trustworthy.
## Potential Business Impact

- Unauthorized access to sensitive information
- Modification of security configurations
- Creation of unauthorized accounts
- Disruption of business operations
- Potential loss of data confidentiality and integrity

## Recommended Immediate Actions

1. Escalate the incident to the security team.
2. Preserve relevant authentication and audit logs.
3. Verify activity with the administrator through
   a trusted communication channel.
4. Review active sessions and subsequent account activity.
5. Consider session revocation and temporary account
   restrictions under approved incident response procedures.

## Recommended Preventive Controls

- Enforce phishing-resistant multi-factor authentication.
- Implement authentication rate limiting.
- Apply the principle of least privilege.
- Implement privileged access management.
- Configure alerts for repeated authentication failures
  followed by successful privileged logins.
- Conduct periodic user access reviews.

## Evidence

- [Original authentication log](../logs/auth.log)
- [Failed logins](../evidence/failed_logins.txt)
- [Failed login summary](../evidence/failed_login_summary.txt)
- [Suspicious IP activity](../evidence/suspicious_ip_activity.txt)

## Investigation Limitations

This investigation used a synthetic dataset containing
25 authentication events.

Endpoint telemetry, MFA records, account ownership
verification and post-authentication activity were
unavailable.

Successful authentication was observed. Unauthorized
access and malicious intent remain unconfirmed.

## Conclusion

The investigation identified suspicious authentication
patterns consistent with possible brute-force and
password spraying activity.

The successful administrator authentication warrants
immediate escalation and further investigation due
to the potential impact of privileged account compromise.
