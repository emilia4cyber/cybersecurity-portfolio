# Timeline and Evidence (UTC)

* **10 Dec, 21:58 – Password spraying (T1110.003):** Targeting seven accounts.

  ![Password spraying (T1110.003)](screenshots/01-password-spraying.png)
* **22:14 – Initial access (T1078):** Successful VPN login with the username `t.hoffmann`. MFA was not enforced.

  ![Initial access (T1078)](screenshots/02-vpn-login-without-mfa.png)
* **22:33–22:47 – Discovery (T1069.002, T1059.001):** The attacker explored the environment (commands: `whoami /all`, `net group "Domain Admins" /domain`) and downloaded a script.

  ![Discovery (T1069.002, T1059.001)](screenshots/03-discovery-and-script-download.png)
* **22:49 – Persistence (T1053.005):** A scheduled task ("OneDrive Sync Helper") was created to execute the script every 10 minutes.

  ![Persistence (T1053.005)](screenshots/04-scheduled-task.png)
* **22:59–02:29 – Recurring connections:** The computer "WS-ENG-11" regularly connected to IP `203.0.113.77` approximately every 10 minutes.

  ![Recurring connections](screenshots/05-regular-connections.png)
* **23:18 – Credential access (T1003.001):** A command was executed to dump LSASS memory on WS-ENG-11. We don't have proof of whether it was successful.

  ![LSASS memory dump command](screenshots/12-lsass-dump-command.png)

* **23:39 – Lateral movement (T1021.001):** The account `adm.krueger` logged in to SRV-FILE01 from WS-ENG-11.

  ![adm.krueger login to SRV-FILE01](screenshots/13-admin-login-to-file-server.png)

* **23:54 – File preparation (T1560):** The Finance and Engineering folders were compressed.

  ![File preparation (T1560)](screenshots/06-folders-compressed.png)
* **11 Dec, 00:21 – Possible data exfiltration (T1048):** Approximately 1.87 GB (bytes_out: 1873400211) was uploaded from SRV-FILE01 to an external destination (`files-sync-portal.example`, IP `203.0.113.77`).

  ![Possible data exfiltration (T1048)](screenshots/07-large-upload.png)
* **01:12 – Archive deletion (T1070.004):** The archive was deleted.

  ![Archive deletion (T1070.004)](screenshots/08-archive-deleted.png)
* **01:21–01:32 – Recovery blocked (T1489, T1490):** `adm.krueger` logged in to the backup server `SRV-BKP01` (01:21) and stopped the backup service there. Shadow copies were then deleted and recovery options disabled on `SRV-FILE01`.

  ![Recovery blocked (T1489, T1490)](screenshots/09-backup-and-recovery-disabled.png)
* **01:42 – Ransomware data encryption (T1486):** A suspicious program ("svchost32.exe") was executed against the shared folders ("D:\Shares").

  ![Ransomware data encryption (T1486)](screenshots/10-encryptor-started.png)

  ![Ransomware data encryption (T1486)](screenshots/11-file-server-activity.png)
* **From 01:45 – Lateral movement attempts (T1021.002):** SRV-FILE01 attempted to connect to 4 other computers over port 445 but the attempts were unsuccessful.

  ![Blocked connections on port 445](screenshots/14-blocked-smb-connections.png)


## Indicators of Compromise

| Type | Indicator | Description |
|---|---|---|
| IP address | `203.0.113.45` | Password spraying and VPN login |
| IP address | `203.0.113.77` | Script download, recurring connections, upload |
| Domain | `cdn-update-check.example` | Script source and recurring connections |
| Domain | `files-sync-portal.example` | Upload destination |
| Account | `t.hoffmann` | Likely compromised |
| Account | `adm.krueger` | Likely compromised |
| File | `C:\ProgramData\cache\u.ps1` | Run by the scheduled task |
| File | `C:\ProgramData\cache\d.dmp` | Memory dump target |
| File | `C:\ProgramData\cache\q4.zip` | Archive, later deleted |
| File | `C:\ProgramData\cache\svchost32.exe` | Suspected encryptor |
| File extension | `.falk` | Encrypted files |
| Scheduled task | `OneDrive Sync Helper` | Persistence |
