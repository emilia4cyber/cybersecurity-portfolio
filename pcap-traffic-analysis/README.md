# PCAP Traffic Analysis Report

![PCAP traffic analysis](https://img.shields.io/badge/PCAP%20traffic%20analysis-368cf9?style=flat-square)

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** DynamiteLab


## Overview
Analyzed network traffic from **Malware Traffic Analysis (July 19, 2019)** using **DynamiteLab**.

## Summary
- **High TCP Traffic (56.87%)**: Possibly large file transfers; the share alone does not indicate a problem.
- **DNS Traffic (34.60%)**: Possible DNS tunneling.
- **Unknown Traffic (15.17%)**: Further analysis needed (potential malware).
- **Long Connections & Large Data (7.2MB sent)**: Investigate for malicious activity.

## Next Steps
- Inspect "Unknown" traffic with **Wireshark**.
- Cross-check findings with **VirusTotal** and perform endpoint analysis.
