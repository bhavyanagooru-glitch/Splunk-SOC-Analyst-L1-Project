# Splunk-SOC-Analyst-L1-Project
Splunk-Based Security Log Analysis &amp; Threat Detection using Splunk Enterprise SIEM. Includes security log monitoring, failed login detection, brute-force analysis, suspicious IP investigation, SPL queries, SOC dashboard creation, and security alert configuration.
Splunk-Based Security Log Analysis & Threat Detection

Project Overview

This project demonstrates security log monitoring and threat detection using Splunk Enterprise (SIEM).

The main objective is to analyze authentication logs, identify failed login attempts, detect possible brute-force activity, investigate suspicious source IP addresses, and configure security alerts.

Project Domain: Cybersecurity – Blue Team
Target Role: SOC Analyst L1
SIEM Tool: Splunk Enterprise
Environment: Windows Lab Environment

Project Objectives

- Analyze security and authentication logs.
- Identify successful and failed login attempts.
- Detect repeated failed login attempts.
- Investigate suspicious source IP addresses.
- Monitor unusual authentication activities.
- Create a SOC security monitoring dashboard.
- Configure failed-login security alerts.

Tools & Technologies

Tool| Purpose
Splunk Enterprise| SIEM and log analysis
Windows| Lab environment
Sample Security Logs| Practice dataset
SPL| Search Processing Language
Web Browser| Splunk dashboard access

Project Workflow

Stage 1 – Splunk Setup

- Open Splunk Enterprise.
- Log in to Splunk.
- Understand the Splunk Home Dashboard.
- Learn Search & Reporting.

Stage 2 – Collect Security Logs

- Understand Windows/Linux authentication logs.
- Prepare sample security log files.
- Identify login success and failure events.

Stage 3 – Upload Logs into Splunk

- Select Add Data.
- Choose Upload.
- Upload the sample security log file.
- Configure source type and index.
- Review and submit.

Index: main
Sourcetype: security_logs

Stage 4 – Search & Analyze Logs

- Learn SPL basics.
- Search events.
- Filter failed logins.
- Find successful logins.
- Understand timestamps and fields.

Stage 5 – Failed Login Detection

- Identify failed login attempts.
- Find usernames.
- Find source IP addresses.
- Count failed attempts.

Stage 6 – Brute Force Attack Detection

- Identify repeated failed logins.
- Group events by IP address.
- Find suspicious login patterns.
- Investigate possible brute-force attempts.

Stage 7 – Suspicious IP Investigation

- Identify suspicious source IPs.
- Check login activity.
- Compare failed and successful attempts.
- Document investigation findings.

Stage 8 – Threat Detection

- Identify unusual login activity.
- Detect repeated authentication failures.
- Investigate suspicious connections.
- Consider relevant MITRE ATT&CK techniques.

Stage 9 – Dashboard Creation

Created a SOC Security Monitoring Dashboard with:

- Total failed login attempts.
- Top suspicious IP addresses.
- Brute-force detection trend chart.

Stage 10 – Alert Configuration

- Create saved searches.
- Configure failed-login alerts.
- Set alert conditions.
- Review alert status.

Stage 11 – Incident Investigation & Reporting

- Investigate detected events.
- Record findings.
- Document evidence.
- Suggest remediation steps.

Stage 12 – Final Project Documentation

- Prepare project report PDF.
- Capture practical screenshots.
- Create GitHub repository.
- Upload README and evidence.
- Add project to resume.

SPL Queries

1. Search All Security Events

index=main sourcetype=security_logs

2. Count Login Events by Status

index=main sourcetype=security_logs
| stats count by status

3. Failed Login Attempts by IP

index=main sourcetype=security_logs status=failed
| stats count as failed_attempts by src_ip
| sort -failed_attempts

4. Compare Failed and Successful Logins

index=main sourcetype=security_logs
| stats count(eval(status="failed")) as Failed
count(eval(status="success")) as Successful by src_ip

5. Identify Repeated Failed Logins

index=main sourcetype=security_logs status=failed
| stats count as failed_attempts by src_ip
| where failed_attempts >= 3

Practical Findings

In the final sample dataset:

Source IP| Failed| Successful
192.168.1.10| 0| 3
192.168.1.15| 0| 3
192.168.1.20| 12| 0
192.168.1.30| 3| 3
192.168.1.40| 6| 0
Total| 21| 9

Total Events: 30

The IP address 192.168.1.20 recorded the highest number of failed login attempts, followed by 192.168.1.40.

These IP addresses were identified for further investigation in the sample environment.

Security Recommendations

- Implement Multi-Factor Authentication (MFA).
- Use strong password policies.
- Monitor repeated failed login attempts.
- Investigate suspicious source IP addresses.
- Review successful logins after repeated failures.
- Configure appropriate SIEM alerts.
- Maintain regular security log monitoring.

Project Outcome

Successfully performed sample security log analysis using Splunk Enterprise, identified failed login patterns, investigated suspicious IP addresses, created a SOC monitoring dashboard, and configured a failed-login alert.

Conclusion

This project provided practical exposure to SIEM operations, security log analysis, SPL queries, authentication monitoring, suspicious activity investigation, dashboard creation, and basic alert configuration.

Project Category: Cybersecurity | Blue Team | SOC Analyst L1
