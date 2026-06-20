# SIEM Home Lab — Wazuh Security Monitoring

## Project Overview
Built a fully functional Security Information and Event Management (SIEM) 
system in a virtualized home lab environment to simulate real-world SOC 
analyst workflows. The lab monitors a Windows endpoint, detects suspicious 
activity, and generates alerts using custom detection rules.

## Architecture
- **Wazuh Manager** — Ubuntu Server 22.04 VM running Wazuh 4.7 all-in-one
- **Monitored Endpoint** — Windows 10/11 physical machine (hostname: V4LKYR13)
- **Network** — Host-Only adapter for VM-to-endpoint communication
- **Telemetry** — Sysmon with SwiftOnSecurity config for rich Windows logging

## Tools Used
- Wazuh 4.7
- VirtualBox
- Ubuntu Server 22.04
- Windows 10/11
- Sysmon (SwiftOnSecurity config)
- OpenSearch Dashboards

## What I Built

### Dashboards
- **Login Activity Monitor** — tracks failed/successful logins, 
  authentication patterns, and login success vs failure ratio
- **Suspicious Admin Activity** — monitors new user creation, 
  admin group changes, privilege use, and PowerShell execution

### Custom Alert Rules
- **Rule 100001** — Brute force detection: fires when 5+ failed 
  logins occur within 60 seconds
- **Rule 100002** — Privilege escalation detection: fires when a 
  new account is added to the Administrators group

### Investigation Reports
- Brute Force Login Attempt investigation
- New Admin Account Creation investigation

## Skills Demonstrated
- SIEM deployment and configuration
- Windows endpoint telemetry with Sysmon
- Log analysis and correlation
- Custom detection rule writing
- Security dashboard creation
- Incident investigation and reporting
- Virtualized lab environment design

## Project Structure
```
siem-home-lab/
├── dashboards/          # Dashboard screenshots
├── alert-rules/         # Custom Wazuh detection rules
└── reports/             # Incident investigation reports
```