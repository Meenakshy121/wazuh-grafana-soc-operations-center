# Investigation Note: Windows Failed Logon

## Summary

A controlled failed sign-in test on the Windows 11 endpoint generated Windows Security Event ID **4625**. Wazuh detected the event with Rule ID **60122**, level **5**.

## Observed details

- Endpoint: Windows 11 lab endpoint, Wazuh Agent ID 001
- Windows Event ID: 4625 — failed logon
- Wazuh Rule: 60122 — Logon Failure - Unknown user or bad password
- Logon type: 2 (interactive)
- Observed source address: 127.0.0.1 (loopback)
- Logon process: User32
- Authentication package: Negotiate
- Status: 0xc000006d

## Analyst interpretation

The loopback address is local to the endpoint and does not establish an external source. A failed logon by itself does not prove malicious activity. The rule's MITRE ATT&CK mapping T1531 is rule metadata; it is not evidence that an account was removed.

## Suggested triage pivots

For a real investigation, correlate repeated 4625 events by account, endpoint and time; review workstation and source context; compare with successful 4624 logons; and determine whether the activity matches expected user behavior. Escalate only when corroborating evidence supports suspicious activity.

## Scope

This was a controlled lab validation, not a confirmed real-world incident.
