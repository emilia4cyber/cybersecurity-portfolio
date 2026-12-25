# Detection rules

This folder has two rules. A detection rule tells a security tool what to look for in logs, so that it can raise an alert.

**Sigma** is a common way of writing these rules, so they can be converted for different security tools. **YAML** (`.yml`) is the plain text format the rules are written in: each line is a name and a value, and the indentation shows what belongs together.

## How to read a rule

| Line in the file | What it means |
|---|---|
| `title` | The name of the rule |
| `description` | What the rule is looking for |
| `logsource` | Which logs to search |
| `detection` | What has to appear in those logs |
| `condition` | How the search terms are combined |
| `falsepositives` | Normal activity that could also trigger the alert |
| `level` | How serious the alert is |
| `tags` | The matching MITRE ATT&CK technique |

## Rule 1: Password spraying
File: [`password-spraying.yml`](password-spraying.yml)

Password spraying means trying a few passwords on many accounts. The rule raises an alert when one IP address fails to log in to five or more different accounts within 15 minutes. `4625` is the Windows code for a failed login.

**What to do**
1. Check whether a login from the same IP address later succeeded.
2. Block the IP address, unless it belongs to the company.
3. If an account was accessed, disable it and reset its password.
4. Make sure multi-factor authentication is required.
5. Check what the account did after logging in.

## Rule 2: Recovery disabled
File: [`recovery-disabled.yml`](recovery-disabled.yml)

Windows can keep earlier copies of files, called shadow copies. Attackers often delete them before encrypting data, so the victim cannot easily restore it. The rule looks for PowerShell commands that delete these copies or turn off Windows recovery.

**What to do**
1. Check whether an administrator planned this change.
2. If not, disconnect the computer from the network, but leave it switched on.
3. Disable the account that ran the command.
4. Check that the backups are safe.
5. Save the evidence and look for the same commands on other computers.

## Limits
These are practice rules. They have not been tested in a security tool, and field names may need to be changed to match real logs.
