# Wireshark Network Traffic Analysis

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** Wireshark, VirusTotal


**Objective:** Analyzing network traffic to detect security threats (no anomalies found)

Date of Analysis: 21.01.2025, 13:22

**Tools Used:**
- Wireshark
- VirusTotal (for threat intelligence)

## Network Traffic Overview
- Total Packets Captured: 10582
- Common Protocols Detected: HTTP, DNS, TLS, UDP & TCP

![Protocol hierarchy statistics](images/wire-001-000.png)

- Capture duration: 5 minutes
- Test website: [www.emag.ro](http://www.emag.ro/)

## Filters Used

### SYN Packets
The reason was to monitor TCP handshakes and to find potential issues in the connection initiation phase.

![SYN packets filter](images/wire-002-001.png)

### Dropped or Out-of-Order Packets
Checked for packet drops or reordering that could indicate problems responsible for a slower or a less reliable network.

![Dropped or out-of-order packets filter](images/wire-002-002.png)

### TCP Handshakes and Connections
In order to detect abnormal connection attempts or interruptions.

![TCP handshakes filter](images/wire-003-003.png)

### Presence of larger packets
Filter used to expose the presence of large data transfers or potential issues. Even though I could find many large packets (e.g: 3998 bytes), the source IP is familiar and follows the usual network behavior, which leads to the conclusion that this packet is simply normal traffic.

![Large packets filter](images/wire-003-004.png)

![Large packet details](images/wire-004-006.png)

### SSH Brute-Force Detection
Applied this filter to detect any unusual SSH connection attempts indicating brute-force attacks.

![SSH brute-force filter](images/wire-004-005.png)

### Virus Check for IP
Checked for signs of malware using Virustotal.com of the destination IP address 10.10.41.135.

![VirusTotal result](images/wire-005-007.png)

## Results
**No Anomalies Found**: After applying the above mentioned filters, I could observe no suspicious behavior or anomalies.

The attached screenshots can clearly state that no issues were identified during the network analysis.

## Further recommendations
- maintaining the current configuration of network devices, DNS servers, and security tools.
- regular monitoring of network traffic to establish baseline metrics; this way if the traffic volume or patterns deviate in the future, it will be easier to detect anomalies.
- proactive monitoring with a focus on DNS.
