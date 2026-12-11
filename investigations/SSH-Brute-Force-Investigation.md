 
# SSH Brute Force Investigation

## Alert Summary

A Splunk detection identified multiple failed SSH authentication attempts targeting the Linux host "soclab".

## Environment

Source IP:
192.168.1.167

Target Host:
soclab

Target IP:
192.168.1.131

## Investigation

A review of Linux authentication logs revealed repeated failed login attempts originating from the same source system.

The failed login count exceeded the configured detection threshold of five events.

The activity was detected through Splunk analysis of SSH authentication logs forwarded by the Splunk Universal Forwarder.

## Findings

- 11 failed SSH login attempts observed
- Single source IP involved
- Detection threshold exceeded
- Alert triggered successfully

## Impact Assessment

The observed pattern is consistent with SSH brute-force activity against a Linux server.

## Verdict

True Positive


## Reasoning
The activity was intentionally generated within a controlled home-lab environment for detection testing purposes. Although the observed pattern is consistent with SSH brute-force behavior, the source system, target system, and activity were authorized and performed by the analyst as part of a security monitoring exercise. 

## Action Taken
Detection logic validated successfully. No containment or remediation actions required.


## Recommendations

- Monitor source system activity
- Review successful SSH logins
- Implement account lockout policies
- Restrict SSH access where possible

## Skills Demonstrated

- Linux Log Analysis
- Splunk SPL
- Detection Engineering
- Alert Triage
- Security Monitoring
