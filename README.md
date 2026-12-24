# Distributed SOC and Automated Defence Lab

This is a self-project where I set up a small SOC lab to practise monitoring, alert triage and response.

I used Wazuh as the central SIEM, with Sysmon providing detailed telemetry, to monitor Windows and Linux endpoints.

## What's in the lab

- **Wazuh SIEM** for collecting logs and raising alerts
- **Sysmon** for endpoint telemetry
- **Windows and Linux endpoints** as the monitored machines

## How it flows

Endpoint activity → Wazuh agent → Wazuh manager → alert → active response

## What I built

I set up automated active-response workflows that:

- isolate a compromised host
- block a malicious IP address
- terminate a rogue process

I then tested the path from alert to containment, to make sure it supports faster triage and response.

## Skills I practised

Log analysis, alert triage, endpoint monitoring and incident response.

## Files

- `configs/agent-sysmon.xml`: agent setting to collect Sysmon events on Windows
- `configs/manager-active-response.xml`: blocks source IPs after brute-force alerts (Linux and Windows)
- `rules/local_rules.xml`: alert for encoded PowerShell commands

> These are starter examples that still need testing in the lab. Host isolation and process termination scripts are not included in this repo.
