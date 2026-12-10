# SOC Operations Center — Evidence

Nine selected screenshots from the Wazuh and Grafana learning lab. These screenshots document controlled validation tests and the dashboard view captured during the lab.

## Wazuh alert investigation

### 1. Failed Windows logon alert
![Wazuh failed logon result](01-wazuh-failed-logon.webp)

### 2. Failed logon event details
![Failed logon event details](02-failed-logon-event-details.webp)

### 3. Windows Security Event ID 4625
![Windows Event ID 4625 details](03-windows-event-4625-details.webp)

### 4. MITRE ATT&CK rule mapping
![Wazuh rule MITRE ATT&CK mapping](04-mitre-attack-rule-mapping.webp)

## File Integrity Monitoring

### 5. FIM detection alert
![Wazuh FIM detection](05-wazuh-fim-detection.webp)

### 6. FIM file modification details
![FIM modification details](06-fim-file-modification-details.webp)

## Grafana SOC dashboard

### 7. Dashboard overview
![Grafana dashboard overview](07-grafana-dashboard-overview.webp)

### 8. Dashboard middle panels
![Grafana dashboard middle panels](08-grafana-dashboard-middle.webp)

### 9. Dashboard lower panels
![Grafana dashboard lower panels](09-grafana-dashboard-lower-panels.webp)

## Evidence notes

- Failed-login evidence shows a controlled Windows Security Event ID 4625 test.
- The MITRE ATT&CK mapping shown is Wazuh rule metadata; it is not proof that an attack occurred.
- FIM evidence shows a controlled modification to a dedicated test file.
- Grafana counts depend on the selected time range at capture time.
- These are lab validation screenshots, not evidence of production monitoring.
- Privacy masks are used for personal endpoint identifiers, machine-account values, local Windows profile details and private lab IP values.
