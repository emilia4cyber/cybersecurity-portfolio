# Executive Summary

*Fictional practice case. Assessment based on the logs available on 11 December 2026.*

## What happened
Files on the company's main file server, `SRV-FILE01`, were encrypted during the night of 10–11 December. The attacker most likely gained access through the VPN using an account without multi-factor authentication (MFA), and later used an administrator account to access the file server.

## Business Impact
* **Availability:** Files on `SRV-FILE01` can no longer be opened.
* **Recovery:** The backup service was stopped and recovery options were disabled. The integrity and availability of existing backups remain unconfirmed.
* **Confidentiality:** Finance and Engineering data may have been stolen. The folders were compressed and a large data transfer followed, but this still needs to be confirmed.
* **Further spread:** Attempts to connect to four other computers were blocked, suggesting that the attacker may have tried to spread the attack.

## Immediate priorities
1. **Isolate affected systems** (disconnect `SRV-FILE01`, the backup server `SRV-BKP01` and other compromised workstations from the network, while preserving evidence for forensic investigation).
2. **Secure compromised accounts** (disable affected accounts, reset passwords and enforce MFA for all VPN access).
3. **Check backup integrity** (verify that offline or immutable backups are available and have not been affected).
4. **Investigate possible data theft** (review firewall, proxy and network logs to identify what was transferred, to which destination and when).

## Management decisions and next steps
1. Enforce MFA for all remote access, especially VPN connections.
2. Implement least-privilege access.
3. Improve backup protection by maintaining offline or immutable backups.
4. Strengthen monitoring to detect unusual login patterns.
