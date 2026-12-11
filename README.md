# SSH Brute Force Detection

## Overview

This project demonstrates the detection and investigation of SSH brute-force activity using Ubuntu Linux and Splunk Enterprise.

## Lab Environment

### Defender

- Splunk Enterprise
- Windows Host (192.168.1.111)

### Target

- Ubuntu Server (soclab)
- IP: 192.168.1.131

### Attacker

- Ubuntu VM
- IP: 192.168.1.167

## Objectives

- Generate SSH brute-force activity
- Collect Linux authentication logs
- Detect failed login attempts in Splunk
- Create a detection query
- Investigate the resulting alert
- Document findings

## Skills Demonstrated

- Linux Administration
- Splunk SPL
- Detection Engineering
- Log Analysis
- Incident Investigation
- SOC Operations
