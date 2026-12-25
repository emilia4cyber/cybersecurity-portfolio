# Windows Locker Ransomware Analysis

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** OpenCTI, AlienVault OTX


## Introduction
This report provides an in-depth analysis of **Windows Locker Ransomware**, a new cyber threat targeting organizations across various industries. 
Using OpenCTI, I have mapped the tactics, techniques, and procedures (TTPs) associated with this ransomware to the MITRE ATT&CK framework, analyzed its Indicators of Compromise (IOCs), and provided valuable tips for detection and mitigation.

---

## 1. Threat Intelligence Collection
- **Methodology:**
   - I started my search for recent cybersecurity incidents in the tool OpenCTI
  - I navigated to **Reports** in OpenCTI and used the keywords: `malware, spyware, ransomware, apt` along with a date filter to identify incidents from the past month (January 2025).
  - I selected the incident **"WINDOWS LOCKER RANSOMWARE"**, dated **January 29, 2025**. (see screenshots [here](https://ibb.co/rfHdxfdn) and [here](https://ibb.co/9mr2PzJB))
- **Background Information:**
  - According to [AlienVault OTX](https://otx.alienvault.com/pulse/6799e67e09b17526ac9ca19a), Windows Locker represents a new type of ransomware strain, which:
    > "Targets victims by encrypting files and appending the `.winlocker` extension. Upon infection, it drops a ransom note named `Readme.txt` with instructions for contacting the attacker. Written in .NET, this sophisticated malware modifies registry keys for persistence, deletes shadow copies, and disables system defenses. It employs AES encryption with a 256-bit key, creates autorun entries, replicates onto removable drives, and disables Windows Defender and Task Manager. The ransomware generates a unique identifier for infected systems, retrieves the local IP address, and includes personalized details in the ransom note. It also modifies the desktop background as part of its psychological impact."
    


## 2. MITRE ATT&CK Mapping and Threat Actor Analysis

  - I started the investigation by checking **Threat Actors** and **Intrusion Sets** in OpenCTI for any known associations with Windows Locker; no direct links were found.
- **MITRE ATT&CK Techniques Identified:**
  - **T1486** - Data Encrypted for Impact  
    *(in this case with AES-256)*
  - **T1112** - Modify Registry  
    *(for persistence)*
  - **T1490** - Inhibit System Recovery  
    *(deletes shadow copies and system backups to prevent recovery)*
  - **T1083** - File and Directory Discovery  
    *(searches in system directories for as much data as possible)*
  - **T1082** - System Information Discovery  
    *(gathers information on hostname, OS version, and hardware configurations before the attack)*
    
    You can also have a look at the [screenshot](https://ibb.co/chv6kM0R) with the MITRE ATT&CK mappings in OpenCTI (Knowledge section) 

---

## 3. Indicators of Compromise (IOCs) Analysis
- **IOCs Collected from OpenCTI and AlienVault OTX:**
  - **File Hashes:**
    - **File Hash MD5:** `5c86de54f31352ead8d2b3e573ea42fd`
    - **File Hash SHA256:** `1f32f454ba32de5e0b7ed429b3542cdb0a9f826f5f5146f206baf074ec1abfe0`
    - **URL:** `http://y2kid.xyz/mainpage/internets.jpg`
    - **Domain:** `y2kid.xyz`
    Screenshot attached [here](https://ibb.co/mFCGNS41)! 

- **Verification results with VirusTotal:** 
    - 52 out of 71 security vendors flagged both hashes as malicious.(check [screenshot](https://ibb.co/jsPpW7r))
    - Only 4 out of 96 vendors flagged domain and URL as malicious, so these two indicators have lower confidence and need further checking. (check [screenshot](https://ibb.co/mFh330Vt))
---

## 4. Detection and Mitigation Strategies against Windows Locker Ransomware

- **Detection Techniques:**
  - Use an up-to-date Endpoint Detection and Response (EDR) system to block .NET-based malware or ransomware like Windows Locker.
  - Monitor Windows Event Logs.
  - Implement tools like Splunk for detecting patterns associated with the “Windows Locker” ransomware.
  
- **Mitigation Strategies:**
  - Isolate sensitive or critical data from external networks (including backup systems).
  - Regularly update and patch systems to remediate any vulnerability which Windows Locker can exploit.

---

## Conclusion
- Windows Locker ransomware adopts advanced techniques for encryption, persistence, and defense evasion.
- As SOC analysts we would have to adopt different approaches against this type of threat: EDR, SIEM, network segmentation, clear incident response plans.
