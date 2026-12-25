# Incident Response Plan

*Fictional practice case – Falkenrad Components*

## 1. Evidence Preservation
Before making changes to affected systems:

* Preserve forensic evidence from `WS-ENG-11`, `SRV-FILE01` and `SRV-BKP01`, including memory and disk images where possible.
* Secure VPN, Windows, PowerShell and network logs to prevent them from being overwritten.
* Record all investigation and response activities, including timestamps and responsible persons.
* Maintain a clear chain of custody for collected evidence (for recording who did what and when).

## 2. Containment
The priority is to prevent further spread while minimizing disruption to business operations.

* Isolate `WS-ENG-11`, `SRV-FILE01` and `SRV-BKP01` from the network.
* Disable the potentially compromised accounts `t.hoffmann` and `adm.krueger`, end their sessions and reset their passwords.
* Block suspicious IP addresses and domains identified in the investigation, after verifying them against the evidence (`203.0.113.45`, `203.0.113.77`, `cdn-update-check.example` and `files-sync-portal.example`).
* Enforce MFA for all VPN connections.

## 3. Eradication
Remove the attacker's access and identify any remaining malicious activity.

* Investigate and remove the suspicious scheduled task `OneDrive Sync Helper` and related files (like `svchost32.exe`) after preserving the relevant evidence.
* Search other systems for the same files or scheduled tasks.
* Check whether administrator accounts, domain controllers or other critical systems were compromised.
* Reset affected credentials and review privileged access. If a domain compromise is confirmed, plan the necessary domain-wide recovery measures.

## 4. Recovery
Restore business operations safely and verify that systems are clean.

* Identify a backup from before the incident and verify its integrity.
* Restore affected systems in an isolated environment before reconnecting them to the production network.
* Prioritize critical business systems and coordinate restoration with the relevant business departments.
* Continuously monitor restored systems for unusual logins or suspicious processes.

## 5. Post-Incident Activities
Review the incident and improve security measures to reduce the risk of recurrence.

* Conduct a lessons-learned session with IT, Information Security and relevant business stakeholders.
* Identify weaknesses in VPN security, MFA, privileged access and backup protection.
* Update incident response procedures and detection rules based on the findings.
* Assign an owner and deadline to each remediation action.
