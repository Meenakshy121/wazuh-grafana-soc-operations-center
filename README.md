# SOC Operations Center

**Personal cybersecurity portfolio project — Wazuh SIEM, Grafana and Windows endpoint monitoring**

A hands-on Security Operations Center (SOC) lab built to collect, investigate and visualize endpoint security telemetry. The lab uses an Ubuntu Server host for the Wazuh stack, a Windows 11 endpoint with the Wazuh agent, and Grafana dashboards backed by the Wazuh Indexer.

> **Project scope:** isolated learning/portfolio lab. This is not a production SOC deployment and does not claim enterprise-scale detection coverage.

## Architecture

```text
Windows 11 endpoint
  └── Wazuh Agent
        │ security telemetry (1514/TCP)
        ▼
Ubuntu Server 24.04.5 LTS
  ├── Wazuh Manager
  ├── Wazuh Indexer
  ├── Filebeat
  ├── Wazuh Dashboard
  └── Grafana + OpenSearch data source
        │
        └── Grafana visualizes indexed Wazuh alerts
```

The lab uses VirtualBox networking with NAT for outbound connectivity and a host-only network for private access to the dashboards. The Ubuntu host-only address was configured as `192.168.56.10/24` and verified after a reboot. Do not expose the management interfaces to the public internet.

## Technology stack

| Component | Version / role |
|---|---|
| Ubuntu Server | 24.04.5 LTS |
| Wazuh | 4.14.1 stack |
| Windows endpoint | Windows 11 |
| Wazuh Agent | 4.14.11 |
| Grafana OSS | 13.3.2 |
| OpenSearch Grafana plugin | 2.34.7 |
| Filebeat | Ships Wazuh alert data to the indexer |
| MITRE ATT&CK | Technique/tactic context where mapped by Wazuh rules |
| VirtualBox | Virtualized lab environment |

## Implemented and validated

### 1. Endpoint monitoring
- Enrolled a Windows 11 endpoint as Wazuh Agent ID `001`.
- Confirmed the endpoint reports **Active** in Wazuh.
- Confirmed the Wazuh services and Grafana service were active during the latest lab verification.

### 2. Failed Windows logon investigation
- Generated a controlled Windows failed-logon event: Event ID `4625`.
- Wazuh detected it with Rule ID `60122`, level `5`.
- The observed source address was `127.0.0.1` (loopback); this does **not** establish an external attacker.
- The rule carried MITRE mapping `T1531`; this is rule metadata, not proof that an account was removed.

### 3. File Integrity Monitoring (FIM)
- Configured real-time monitoring for a dedicated test directory on the Windows endpoint.
- Modified `fim-final-test.txt` to validate detection.
- Wazuh generated Rule ID `550`, level `7`, with `syscheck.event=modified`.
- The file size and SHA-256 checksum changed. This confirms a file modification, not whether the change was malicious or unauthorized.

### 4. Grafana dashboard
Created a 10-panel dashboard named **SOC Operations Center**:

1. Security Alert Overview
2. Windows Endpoint Activity
3. Successful Windows Logons
4. MITRE ATT&CK Detection Mapping
5. Alert Severity Distribution
6. Top 10 Alert Rules
7. Recent Security Events
8. Security Events Over Time
9. File Integrity Monitoring (FIM)
10. Windows Endpoint Security Events

The dashboard was verified with a **Last 7 days** time range, including historical FIM events. Counts are telemetry totals for the selected time window, not confirmed attack counts.

## Repository contents

- `docs/` — architecture, incident notes and operational runbook
- `evidence/` — selected, reviewed screenshots
- `dashboards/` — [exported SOC Operations Center Grafana dashboard JSON](dashboards/SOC-Operations-Center.json)
- `config-examples/` — sanitized configuration examples only

## Security notes

- This lab uses self-signed certificates; Grafana's data source was configured to skip TLS verification for this isolated lab. This is **not appropriate for production**.
- Use least-privilege accounts, proper certificate validation, RBAC and secret management in production.
- Do not commit passwords, API keys, tokens, private keys, certificates, Wazuh installation archives, backup archives or raw credential material.
- Review screenshots before publishing. Redact personal usernames, hostnames, private IP addresses and any other identifying details where appropriate.
- Keep dashboards and management ports restricted to the private lab network.

## Limitations

- Single-node, single-Windows-endpoint learning environment; no high availability or log redundancy.
- The tested scenarios cover a controlled failed logon and a controlled file modification, not comprehensive attack detection.
- MITRE ATT&CK tags are associations supplied by Wazuh rules and must be validated against event context.
- FIM reports file changes; an analyst must establish authorization, user/process context and business impact.

## Future improvements

- Add one additional controlled Windows detection scenario and document its triage.
- Export the actual Grafana dashboard JSON.
- Add a concise playbook for alert triage: detect, validate, investigate, contain/escalate and document.
- Expand endpoint coverage and test recovery after host/VM restarts.

## Author

Built as a practical cybersecurity portfolio project to demonstrate foundational SIEM deployment, endpoint telemetry, alert investigation, file integrity monitoring and security dashboarding.

## Project report

[View the SOC Operations Center technical report](docs/SOC%20Operations%20Center%20Report.pdf)


> **Import note:** This dashboard was exported from Grafana 13.3.2. When importing into another Grafana instance, select or map the Wazuh OpenSearch data source used by the panels.
