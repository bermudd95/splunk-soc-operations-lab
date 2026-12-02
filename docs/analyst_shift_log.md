# Six-Hour Analyst Shift Log

**Simulation window:** 09:00–15:00, 18 November 2026 (dataset timestamps)  
**Role:** Junior SOC Analyst  
**Environment:** Synthetic Splunk Enterprise lab  
**Shift objective:** Monitor incoming detections, validate evidence, investigate related activity, document dispositions, tune noisy logic, and hand off unresolved items.

> This is a scenario guide. Complete the disposition and evidence fields after running the searches in Splunk; do not treat the suggested scenario outcomes as observed production results.

| Shift block | Focus | Analyst actions | Expected work product |
|---|---|---|---|
| 09:00–10:00 | Queue review and identity | Review authentication failures and successful logons; investigate privileged group change. | Triage notes for INC-1001 and INC-1002. |
| 10:00–11:00 | Account and execution activity | Review new account creation, encoded PowerShell, certutil, scheduled task, and service creation. | Evidence summaries and escalation rationale for INC-1003–1007. |
| 11:00–12:00 | Credential access and DNS | Investigate possible LSASS access and repeated low-prevalence DNS activity. | Endpoint and DNS investigation notes for INC-1008–1009. |
| 12:00–13:00 | Network and phishing | Review large outbound transfer, scanner activity, phishing delivery, and follow-on authentication. | Distinguish suspicious activity from approved scanning; correlate email and identity evidence. |
| 13:00–14:00 | Lateral movement and tampering | Review multi-host logons and security log clearing. | Escalation notes for INC-1012 and INC-1013. |
| 14:00–15:00 | Tuning and handoff | Review benign patch automation, document tuning decisions, summarize unresolved items. | Tuning log and shift handoff summary. |

## Analyst case record template

- **Case / detection:**
- **Event time and search window:**
- **Affected host / identity:**
- **Source / destination:**
- **Evidence reviewed:**
- **Disposition:** True positive / benign positive / false positive / inconclusive
- **Severity rationale:**
- **Escalated to / when:**
- **Next action / owner:**

## Shift handoff template

- Alerts reviewed:
- Confirmed suspicious activity:
- Benign activity / false positives:
- Inconclusive investigations:
- Detection tuning performed or proposed:
- Open cases and next actions:
- Data or telemetry limitations:
