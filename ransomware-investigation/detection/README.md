# Detection rules

This folder contains two detection rules for suspicious activity identified during the investigation.

Detection rules help security teams identify specific patterns in log data and generate alerts when potentially malicious activity is detected.

The rules are written in Sigma, a common format that can be adapted for different SIEM platforms. They use YAML (`.yml`), a simple text format for organizing the rule's settings and conditions.

| Field | Description |
|---|---|
| `title` | Name of the rule |
| `description` | What the rule is designed to detect |
| `logsource` | Type of logs being monitored |
| `detection` | Events or patterns the rule looks for |
| `condition` | Defines when an alert should be triggered |
| `falsepositives` | Legitimate activity that could trigger the rule |
| `level` | Alert severity |
| `tags` | The matching MITRE ATT&CK technique |

---

**File:** [password-spraying.yml](password-spraying.yml)

Password spraying involves trying the same password against multiple user accounts. This rule is designed to detect one IP address generating failed login attempts against five or more different accounts within 15 minutes.

**Recommended response:**
1. Check whether a successful login followed the failed attempts.
2. Investigate the source IP and determine whether it belongs to a legitimate company network.
3. If the activity is confirmed as malicious, block the source and secure any affected accounts.
4. Check whether MFA is enabled for the affected accounts.
5. Review the activity that followed the suspicious login.

---

**File:** [recovery-disabled.yml](recovery-disabled.yml)

Windows can keep earlier copies of files, called shadow copies. Ransomware attackers may try to delete these copies or disable recovery options before encrypting files.

This rule looks for PowerShell commands involving `vssadmin` and `bcdedit` that may indicate an attempt to disable recovery.

**Recommended response:**
1. Check whether an administrator planned this change.
2. If not, disconnect the computer from the network, but leave it switched on (for forensic evidence).
3. Identify the account that executed the commands and secure it.
4. Check whether backups are still available and have not been affected.
5. Look for similar activity on other systems.

---

These rules were created as part of a practice investigation. They have not been tested in a live SIEM environment. Field mappings and detection logic may need to be adjusted depending on the log source and security platform.
