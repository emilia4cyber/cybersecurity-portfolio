# Credential Dumping: related logon events

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** Windows Event Viewer, RDP


In this report, I look at Windows logon events that give useful context when investigating the technique T1003, **Credential Dumping**. No credential dumping tool or technique was run.

According to attack.mitre.org, " Adversaries may attempt to dump credentials to obtain account login and credential material, normally in the form of a hash or a clear text password. Credentials can be obtained from OS caches, memory, or structures. Credentials can then be used to perform Lateral Movement and access restricted information."

I have used **Windows Event Logs** from Event Viewer (Windows logs -> Security) and reviewed 2 main **Event IDs**: **4624 (Logon)** and **4672 (Special Logon)**.

### Event ID Analysis

1. **Event ID 4624: Successful Logon**
   - **Purpose**: This event is logged when a user successfully logs on to a system and it can reveal unusual logon sessions, for example at odd hours or from unexpected IP addresses.
     
    **How I generated test activity**:
     
     a) I had to activate Security Auditing from the Group Policy Editor, mainly the options "Audit Logon Events" and "Audit process tracking". (check [screenshot](https://ibb.co/FqgnPkm8))
     
   b) In Command Prompt I ran a harmless command that opens Control Panel ``` rundll32.exe C:\Windows\System32\shell32.dll,Control_RunDLL ``` (check [screenshot](https://ibb.co/S7xLdz7n))
   
    c) Then I accessed Event Viewer and could observe the following details:
   - **Event Example**:
     ```
     
     Task Category: Logon
     Level:         Information
     Keywords:      Audit Success
     User:          N/A
     Description:   This event is generated when a logon session is created. It is generated on the computer that was accessed.
     The subject fields indicate the account on the local system which requested the logon. This is most commonly a service such as the Server service, or a local process such as Winlogon.exe or Services.exe.

     ```

   - [Screenshot with more details](https://ibb.co/fYNfT06y)
---
2. **Event ID 4672: Special Logon**
   - **Purpose**: This event lets you know whenever an account assigned any "administrator equivalent" user rights logs on and is often associated with the Event ID 4624.
     
   **How I generated it**: The same way as Event ID 4624

   - **Event information according to Event Viewer**:
     ```
     
     Task Category: Special Logon
     Level:         Information
     Keywords:      Audit Success
     User:          N/A
  
     ```

   - [Screenshot with more details](https://ibb.co/1GTRzfNg)
---

### Mitigation Strategies
To mitigate the risks associated with credential dumping, I would recommend the following:
- Applying Multi-Factor Authentication (MFA) for all privileged accounts.
- Regularly monitoring and analyzing logon events to detect suspicious activities.
- Applying least privilege for all users.
- To detect actual dumping attempts, monitoring access to the LSASS process (for example with Sysmon Event ID 10).
---
### Reference
```
https://attack.mitre.org/techniques/T1003/
```
---
### Summary
By examining **Event IDs 4624** and **4672**, I could get insights about **user logons** and **privileged access**. These events do not detect or prevent credential dumping on their own, but they help with an investigation. 
