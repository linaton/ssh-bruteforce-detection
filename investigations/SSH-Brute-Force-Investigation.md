# SSH Brute Force Investigation

## Alert Summary

A Splunk detection identified multiple failed SSH authentication attempts originating from the same source IP.

## Evidence

Source IP:
192.168.1.167

Target Host:
soclab

Observed Activity:
11 failed authentication attempts.

## Analysis

The activity originated from a single source system and repeatedly attempted authentication against the SSH service.

The detection threshold was exceeded, causing the alert to trigger.

## Assessment

The observed pattern is consistent with SSH brute-force activity.

## Verdict

True Positive

## Recommended Actions

- Review source system activity
- Monitor for successful authentication attempts
- Restrict SSH access where appropriate
- Implement account lockout controls

## Skills Demonstrated

- Alert Triage
- Linux Log Analysis
- Splunk Investigation
- Detection Validation
