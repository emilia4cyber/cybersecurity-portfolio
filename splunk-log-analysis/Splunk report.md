# Splunk Enterprise Portfolio

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** Splunk, SPL


This portfolio showcases my hands-on experience with Splunk through real-world exercises.

I want to demonstrate my ability to analyze security logs, detect threats, create dashboards, and automate alerts.

## Exercise 1

**Note**: The data which I used was downloaded from [here](https://docs.splunk.com/Documentation/Splunk/8.0.4/SearchTutorial/Systemrequirements#Download_the_tutorial_data_files) and has the following details:

- **Source**: secure.log
- **Sourcetype**: emilia.logs
- **Host**: splunk exercises

![The secure.log file](images/splunk-001-000.png)

![Search in Splunk](images/splunk-002-001.png)

### 1) Finding failed logins

![Failed password events](images/splunk-002-002.png)

The search returned 8,154 "Failed password" events, which is a lot.

![Count of failed passwords](images/splunk-003-003.png)

### 2) Finding the 10 most frequent failed password attempts
- Done to help identify patterns or anomalies in the log
- The conclusion would be that several attempts are listed under users like *operator, administrator, nginx, web002,* which suggests these could be brute-force or password-spraying attacks, where attackers try many different user accounts.
- In addition, the fact that many failed attempts happen close together could indicate that an automated tool was being used to guess passwords.
- Also, the failed attempts were caused by a variety of source IP addresses, suggesting that these are likely remote access attempts (SSH).

![Top 10 failed password attempts](images/splunk-004-004.png)

### 3) Creating the dashboard with the top users with failed logins
I've used the following query:

![Dashboard query](images/splunk-004-005.png)

And I've obtained the following chart:

![Failed logins by user](images/splunk-005-008.png)

![Detail for user root](images/splunk-005-009.png)

### 4) Failed versus successful logins
I've used the following search to show on a chart the difference between failed and successful logins.

```
sourcetype="emilia.logs" host="splunk exercises" ("Failed password" OR "Accepted password")
| eval login_status=if(match(_raw, "Failed password"), "Failed", "Successful")
| stats count by login_status
```

![Failed versus successful chart](images/splunk-005-006.png)

![Failed logins count on the chart](images/splunk-005-007.png)

In this chart, there were 8,111 failed and 423 successful logins. This search used a different filter from the first count (8,154), so the totals differ slightly.

### Recommendations
I would recommend reviewing who has access to SSH and to harden the authentication methods; instead of passwords we could use SSH keys and MFA.

I would also block suspicious IP addresses that are flagged in firewall logs.

Last but not least, set up alerts in Splunk for repeated failed login attempts, which I have already done (as shown below).

![Alert settings](images/splunk-006-010.png)

Since we suspect a brute force attack, setting the interval to every 5 minutes could be a good option.

Also, I checked the option "Throttle" in order to mute alerts for the same IP for 1 hour to prevent alert spam.

![Alert actions](images/splunk-007-011.png)

## Exercise 2

**Note**: The data used for analysis was taken from [here](https://www.secrepo.com/pe_static/zeus.zip) *(Static information about Zeus binaries)* and uploaded to Splunk with these details:

- **Source/file name**: zeus.zip
- **Sourcetype**: json-too_small
- **Host**: testnow

Here I review static information about Zeus malware files.

### 1) Events and their origin
First we will check when the events occurred and where they came from; we've noticed that they all have the same host.

![Events by time and host](images/splunk-008-012.png)

### 2) Errors
I found no events for “attack”, but 2,207 events contain “error”.

The "Error parsing" warnings could indicate corrupted or deliberately malformed files. The section flags *IMAGE_SCN_MEM_WRITE* and *IMAGE_SCN_MEM_EXECUTE* are normal on their own, but a section that is both writable and executable can be a sign of packing or obfuscation.

![Events containing errors](images/splunk-009-013.png)

### Recommendations
- Implement File Integrity Monitoring, to monitor system files and unexpected file access patterns
- Implement EDR against suspicious memory-based activity for cases where memory is both writable and executable
- Where needed, use sandboxing tools for testing suspicious files or activities
- Use application allowlisting so that only trusted, pre-approved applications are allowed to run
