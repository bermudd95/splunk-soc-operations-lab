# Detection Catalog

The searches below are intended for analyst review against the synthetic shift dataset. MITRE mappings describe the simulated behavior, not confirmed adversary attribution.

| ID | Detection | ATT&CK | Primary triage question | Tuning consideration |
|---|---|---|---|---|
| 01 | Authentication Failure Burst | T1110 | Are failures concentrated on one identity, host, or source? | Tune by source reputation and identity baseline; retain low-and-slow visibility. |
| 02 | Successful Authentication After Failure Burst | T1078 | Does the successful login share source, user, and host with preceding failures? | Correlate on src_ip, user, and host with an explicit time window. |
| 03 | Privileged Group Membership Change | T1098 | Was the group change authorized by a change ticket? | Maintain a governed list of approved identity-management systems; review changes. |
| 04 | Unexpected Account Creation | T1136.001 | Who requested the account and was creation approved? | Exclude only documented provisioning systems and approved change windows. |
| 05 | Encoded PowerShell Spawned by Office Process | T1059.001 | Was the Office parent process expected and is the script approved? | Allowlist signed, managed automation only with owner and path validation. |
| 06 | Certutil Remote File Retrieval | T1105 | Was certutil retrieval part of approved administration? | Tune against approved software distribution hosts and known package hashes. |
| 07 | Unusual Scheduled Task Creation | T1053.005 | Is the task path and execution cadence authorized? | Baseline task names and paths; do not broadly exclude schtasks.exe. |
| 08 | Suspicious Service Installation | T1543.003 | Is the service binary signed and deployed through change management? | Validate service binary path, signer, host role, and change record. |
| 09 | Potential LSASS Credential Dumping | T1003.001 | Is the process accessing LSASS expected and authorized? | Use process access telemetry and command-line context; validate EDR coverage. |
| 10 | Repeated Query to Suspicious or Low-Prevalence Domain | T1071.004 | Is the domain known, newly observed, or associated with a business service? | Use local prevalence and threat-intelligence context; avoid domain-name-only verdicts. |
| 11 | Large Outbound Data Transfer | T1041 | Does transfer volume align with backup or approved data movement? | Baseline by asset role and destination; inspect bytes and transfer timing. |
| 12 | Potential Internal Network Scanning | T1046 | Is the source an approved scanner and are targets in scope? | Use scanner asset inventory and approved scan windows; scope exclusions narrowly. |
| 13 | Suspicious Phishing Email Delivery | T1566.002 | Was the message reported, clicked, or followed by authentication? | Correlate email gateway, URL, endpoint, and identity telemetry. |
| 14 | RDP Logons Across Multiple Hosts | T1021.001 | Are multi-host logons consistent with approved administration? | Validate remote logon type and source; account for jump hosts and admin tools. |
| 15 | Windows Security Audit Log Cleared | T1070.001 | Who cleared the log and what happened immediately beforehand? | Treat log clearing as high priority; do not suppress based solely on admin identity. |
