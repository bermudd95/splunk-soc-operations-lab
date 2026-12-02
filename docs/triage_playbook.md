# SOC Alert Triage Playbook

## 1. Validate the alert
- Confirm the detection search, time range, and triggering event(s).
- Check whether fields parsed correctly and whether duplicate events inflated counts.
- Identify the affected asset, identity, source, destination, and asset criticality.

## 2. Establish context
- Compare activity with the host's normal role and the user's expected behavior.
- Review preceding and subsequent authentication, process, DNS, network, and email events.
- Check for approved maintenance, vulnerability scans, backup activity, and change records.
- Distinguish observed facts from hypotheses.

## 3. Assign a disposition
- **True positive:** Evidence supports the detected suspicious behavior.
- **Benign positive:** The behavior occurred but is authorized and expected.
- **False positive:** The detection condition was met because of noisy or insufficiently specific logic, without the behavior of concern.
- **Inconclusive:** Available telemetry is insufficient to make a defensible determination.

## 4. Prioritize and escalate
Prioritize confirmed credential access, suspicious privileged changes, log tampering, and high-impact assets. Follow the organization's incident severity matrix and escalation policy. This lab does not prescribe production containment actions.

## 5. Document
Record detection, timestamp, affected entities, evidence, disposition, severity rationale, escalation decision, owner, and follow-up. Do not record passwords, tokens, or other secrets.

## 6. Close or hand off
Ensure open cases have an owner, current status, evidence references, and a clear next action. Escalate unresolved high-severity or inconclusive events before shift handoff.
