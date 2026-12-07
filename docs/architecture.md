# SOC Operations Center — Architecture

## Lab topology

- **Windows 11 endpoint:** Wazuh Agent 4.14.11, Agent ID 001.
- **Ubuntu Server:** 24.04.5 LTS, hosting Wazuh Manager, Wazuh Indexer, Filebeat, Wazuh Dashboard and Grafana.
- **Grafana:** 13.3.2 with OpenSearch data source plugin 2.34.7, querying the Wazuh alert index pattern.

## Data flow

1. The Windows endpoint produces security and system telemetry.
2. The Wazuh Agent forwards events to the Wazuh Manager.
3. The Manager analyses events using Wazuh rules and produces alerts.
4. Filebeat forwards alert data to the Wazuh Indexer.
5. Wazuh Dashboard and Grafana query indexed data for investigation and visualization.

## Network

The VirtualBox lab uses NAT for outbound connectivity and a host-only adapter for private host-to-VM access. The Ubuntu host-only interface was configured as `192.168.56.10/24` and verified after a reboot. The Windows host-only address observed during testing was `192.168.56.1`.

Common lab endpoints:
- Wazuh Dashboard: `https://192.168.56.10`
- Grafana: `http://192.168.56.10:3000`
- SSH through configured NAT port forwarding: `ssh -p 2222 meenakshy@localhost`

These are private lab settings, not production deployment instructions. Restrict management interfaces to the lab network.

## Design notes and limitations

This is a single-node, single-endpoint learning lab. It has no high availability, distributed indexer cluster or production-grade certificate/identity design. Grafana's lab data source used self-signed certificate handling with TLS verification skipped; production systems must validate certificates and use least-privilege credentials.
