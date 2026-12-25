# Splunk Enterprise Portfolio

[← Back to portfolio](https://github.com/emilia4cyber/cybersecurity-portfolio) &nbsp;|&nbsp; **Tools:** Splunk, SPL


This portfolio showcases my hands-on experience with Splunk through real-world exercises.

I want to demonstrate my ability to analyze security logs, detect threats, create dashboards, and automate alerts.

## Exercise 1

**Note**: The data which I used was downloaded from [here](https://docs.splunk.com/Documentation/Splunk/8.0.4/SearchTutorial/Systemrequirements#Download_the_tutorial_data_files) we have the following details:

- **Source**: secure.log
- **Sourcetype**: emilia.logs
- **Host**: splunk exercises

![The secure.log file](images/splunk-001-000.png)

![Search in Splunk](images/splunk-002-001.png)

### 1) Finding failed logins

![Failed password events](images/splunk-002-002.png)

It came out that we have about 8154 failed passwords, which is a lot!

![Count of failed passwords](images/splunk-003-003.png)

### 2) Finding the 10 most frequent failed password attempts
- Initiated in order to help us identifying patterns or anomalies in the log
- The conclusion would be that several attempts are listed under users like *operator, administrator, nginx, web002,* which make us think that these could be brute-force attacks, where attackers try many different user accounts.
- On the other hand, the facts that all the failed attempts are happening at the same time, could indicate that an automated tool was being used to guess passwords.
- Also, the failed attempts were caused by a variety of source IP addresses, suggesting that these are likely remote access attempts (SSH).

![Top 10 failed password attempts](images/splunk-004-004.png)

### 3) Creating the dashboard with the top users with failed logins
I`ve used the following query

![Dashboard query](images/splunk-004-005.png)

And I`ve obtained the following chart

![Failed logins by user](images/splunk-005-008.png)

![Detail for user root](images/splunk-005-009.png)

### 4) Failed versus successful logins
I`ve used the following string in order to view on the chart the difference between failed and successful logins.

```
sourcetype="emilia.logs" host="splunk exercises" ("Failed password" OR "Accepted password")
| eval login_status=if(match(_raw, "Failed password"), "Failed", "Successful")
| stats count by login_status
```

![Failed versus successful chart](images/splunk-005-006.png)

![Failed logins count on the chart](images/splunk-005-007.png)

The number of failed logins was 8.111 while the successful logins were 423. (*as per the report created and used)

### Advices
I would recommend to review who has access to SSH and to harden the authentication methods; instead of passwords we could use SSH keys or other MFA.

The other advice would be to block certain suspicious IP adresses, which are blocked or flagged in firewall logs.

And last but not the least, to set up alerts in Splunk for repeated failed login attempts, thing which I already did (as shown below).

![Alert settings](images/splunk-006-010.png)

Since we suspect a brute force attack, setting the interval to every 5 minutes could be a good option.

Also, I checked the option "Throttle" in order to mute alerts for the same IP for 1 hour to prevent alert spam.

![Alert actions](images/splunk-007-011.png)

## Exercise 2

Note: The data used for analysis was taken from [here](https://www.secrepo.com/pe_static/zeus.zip) *(Static information about Zeus binaries)* and uploaded in Splunk under these details:

- **Source/file name**: zeus.zip
- **Sourcetype**: json-too_small
- **Host**: testnow

We will perform a malware analysis.

### 1) Events and their origin
First we will check when the events occurred and where they came from; we`ve noticed that they all have the same host.

![Events by time and host](images/splunk-008-012.png)

### 2) Errors
I`ve found no “attack”, hence 2207 events with “error”.

The "error parsing" could indicate possible file corruption; one more indication of this would be *IMAGE_SCN_MEM_WRITE* and *IMAGE_SCN_MEM_EXECUTE*, which could lead to obfuscation.

![Events containing errors](images/splunk-009-013.png)

### Recommendations
- to implement File Integrity Monitoring, to monitor system files or unexpected file access patterns
- to implement EDR against suspicious memory-based activity due to IMAGE_SCN_MEM_WRITE and IMAGE_SCN_MEM_EXECUTE flags
- to use if it`s the case sandboxing tools for testing suspicious files or activities
- to use application whitelisting so that only trusted, pre-approved applications are allowed to run
