# Assignment 2 Oprec Netics 2026
| NRP | Full Name |
|----------|----------|
| 5025241066 | Naufal Daffa Alfa Zain |

## Project Overview

This repository contains a Wazuh-based monitoring and alerting setup for a manager and an agent. The configuration focuses on Linux host monitoring, custom detection rules, and Discord notification delivery for selected alerts.

## Directory Structure

```text
.
├── README.md
└── src
    ├── wazuh_agents
    │   └── ossec.conf
    └── wazuh_manager
        ├── custom-discord
        ├── custom-discord.py
        ├── local_rules.xml
        └── ossec.conf
```

- `README.md`: Main documentation for this repository.
- `src`: Folder containing the Wazuh manager and agent configuration files.
- `src/wazuh_agents/ossec.conf`: Wazuh agent configuration for connecting to the manager, collecting local telemetry, and enabling endpoint monitoring features such as rootcheck, syscheck, and local log/command collection.
- `src/wazuh_manager/custom-discord`: Shell wrapper used by Wazuh to execute the Python-based Discord integration script.
- `src/wazuh_manager/custom-discord.py`: Custom integration script that reads Wazuh alert JSON, formats a Discord embed payload, and sends the alert to a Discord webhook.
- `src/wazuh_manager/local_rules.xml`: User-defined Wazuh rules for SSH login failures, SSH brute force activity, privilege escalation, critical file changes, Linux security log modification, user creation, and Discord integration testing.
- `src/wazuh_manager/ossec.conf`: Main Wazuh manager configuration covering alerting, log analysis, ruleset loading, agent enrollment, and the custom Discord integration.

## Configuration Summary

- Wazuh manager is configured to receive agent events over TCP port `1514`.
- Wazuh agent is configured to connect to the manager at `20.189.116.138`.
- File Integrity Monitoring is enabled on important Linux paths such as `/etc`, `/usr/bin`, `/usr/sbin`, `/bin`, `/sbin`, `/boot`, and `/var/log`.
- Manager-side log collection includes `/var/log/test.log`, which can be used to trigger the custom test rule.
- Alerts with configured severity are forwarded through the `custom-discord` integration in JSON format.

## Custom_Rules

- Failed SSH login attempts.
- SSH brute force behavior based on repeated failed logins within a short timeframe.
- Privilege escalation attempts through `sudo` and `su`.
- Changes to critical system files.
- Modification of `/var/log/auth.log`.
- New user creation on the monitored system.
- Manual Discord integration testing using a log line containing `test`.

## References

- Wazuh Quickstart  
  https://documentation.wazuh.com/current/quickstart.html

- Wazuh Agent Enrollment Requirements  
  https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/requirements.html

- Wazuh Agent Package Installation (Linux)  
  https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html

- Wazuh File Integrity Monitoring Basic Settings  
  https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/basic-settings.html

- Useful Wazuh Rules and Capabilities for Threat Detection  
  https://medium.com/@ismapersil97/useful-wazuh-rules-and-capabilities-for-threat-detection-e2cc0debabde

- Wazu Lab Setup Reference  
  https://github.com/maddeprana/wazuh-lab-setup/blob/main/local_rules.xml

- Creating a Custom Wazuh Integration  
  https://eugenio-chaves.github.io/blog/2022/creating-a-custom-wazuh-integration/

- Main Documentation  
  https://docs.google.com/document/d/12N_0iQ_xChNwMC0IzZM8Z_yqupqS8fv8rpigaEtzCpg/edit?usp=sharing

- ChatGPT Conversation Reference  
  https://chatgpt.com/share/69d51a89-b558-8322-ab28-32331c87d1ee
