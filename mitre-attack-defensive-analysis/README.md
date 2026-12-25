# MITRE ATT&CK Defensive Analysis on Windows

![MITRE ATT&CK defensive analysis](https://img.shields.io/badge/MITRE%20ATT%26CK%20defensive%20analysis-0550ae?style=flat-square)

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** Windows Event Viewer, RDP


In this practice project I looked at what Windows Event Logs record for activity related to two MITRE ATT&CK areas: Credential Dumping (T1003) and Lateral Movement (TA0008).

## What I did
- Enabled security auditing, ran a command, and reviewed the logon events in Event Viewer. No credential dumping tool or technique was run.
- Connected from one of my own laptops to another over RDP on a personal hotspot, then reviewed the logs and the active session.

## Event IDs reviewed
- **4624 (Logon):** a successful logon. Unusual times or sources are worth checking.
- **4672 (Special Logon):** a logon with administrator-level rights.

These events alone do not prove credential dumping or lateral movement. They have to be read together with other evidence.

## Mitigation
- MFA for privileged accounts
- Regular monitoring of logon events
- Least privilege for all users
- Restricted RDP access

## Files
| File | Content |
|---|---|
| [Credential Dumping Detection.md](https://github.com/emilia4cyber/cybersecurity-portfolio/blob/my-cybersecurity-projects/mitre-attack-defensive-analysis/Credential%20Dumping%20Detection.md) | Logon events and mitigation |
| [Lateral-Movement-RDP.md](https://github.com/emilia4cyber/cybersecurity-portfolio/blob/my-cybersecurity-projects/mitre-attack-defensive-analysis/Lateral-Movement-RDP.md) | RDP test, logs and best practices |
