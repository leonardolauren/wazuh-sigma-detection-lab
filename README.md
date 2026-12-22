# Wazuh-sigma-detection-lab

**end-to-end Linux detection engineering:** telemetry ingestion → attack simulation → custom `Wazuh XML` rules → vendor-agnostic Sigma translation

**The Problem:** Default SIEM rules either miss container-level persistence or bury real attacks in low-severity noise. 

**Solution:** A local Wazuh lab simulating Linux attacks, escalating them with custom XML rules, and translating the logic into Sigma rules.

## Tech stack

SIEM: `Wazuh v4.14.11` single-node stack (Manager, Indexer, Dashboard) on `Docker Desktop (WSL 2)`

Target Endpoint: `ubuntu-target` container running `wazuh-agent`, `rsyslogd`, and `sshd`

Telemetry: `/var/log/auth.log` ingestion + real-time File Integrity Monitoring (`realtime="yes"` `report_changes="yes"`) on `/etc/crontab`


## Detection Matrix

| Attack Scenario | MITRE ATT&CK | Wazuh Custom Rule | Sigma Rule |
| --- | --- | --- | --- |
| SSH Brute-Force | `T1110.001` | [Rule 100001 (Level 10)](rules/wazuh/local_rules.xml) | [lnx_ssh_brute_force.yml](rules/sigma/lnx_ssh_brute_force.yml) |
| Suspicious Local Account Creation | `T1136.001` | [Rule 100002 (Level 12)](rules/wazuh/local_rules.xml) | [lnx_suspicious_local_account.yml](rules/sigma/lnx_suspicious_local_account.yml) |
| Crontab Persistence | `T1053.003` | [Rule 100003 (Level 12)](rules/wazuh/local_rules.xml) | [lnx_crontab_modification.yml](rules/sigma/lnx_crontab_modification.yml) |

## Screenshots

### 1. Wazuh Agent Enrolled & Active
![agent enrolled and active](assets/01_agent_active.png)
### 2. Real-Time FIM Alert on `/etc/crontab` (Rule 550)
![Real-time FIM triggering Rule 550 on /etc/crontab](assets/02_fim_crontab.png)
### 3. Custom Rules Firing Live (`100001`, `100002`, `100003`)
![All three custom rules (100001, 100002, 100003) firing live on ubuntu-agent](assets/03_custom_alerts_events.png)
### 4. Threat Hunting Dashboard & MITRE ATT&CK Breakdown
![Threat Hunting dashboard with MITRE ATT&CK breakdown](assets/03_custom_alerts_dashboard.png)



## Challenges

1. Configuring `vm.max_map_count=262144` in WSL 2 for the Wazuh Indexer for every docker relaunch

2. Ubuntu 24.04 containers don't ship with `systemd` or `/etc/init.d/rsyslog`, so service `rsyslog` start failed and I had to launch `rsyslogd` and `sshd` directly.

3. Tuning `ossec.conf` for real-time FIM on `/etc/crontab` and validating rules with `wazuh-logtest`

## Project Structure

```  
wazuh-sigma-detection-lab/
├── assets/                          # Dashboard and alert verification screenshots
├── rules/
│   ├── wazuh/
│   │   └── local_rules.xml          # Custom Wazuh XML detection rules (100001–100003)
│   └── sigma/
│       ├── lnx_ssh_brute_force.yml
│       ├── lnx_suspicious_local_account.yml
│       └── lnx_crontab_modification.yml
└── notes.md                         # Raw attack logs and lab notes
```

