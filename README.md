# Splunk SOC Operations Lab

A synthetic six-hour SOC analyst shift built for portfolio demonstration and hands-on practice with Splunk Enterprise.

The lab supplies a compact, self-contained dataset, 15 scenario-oriented SPL detections mapped to MITRE ATT&CK techniques, four operational dashboards (screenshot evidence + optional Simple XML), and supporting documentation for alert triage, false-positive analysis, and shift handoff.

## Repository layout

```text
splunk-soc-operations-lab/
├── README.md
├── data/
│   └── soc_shift_events.csv
├── dashboards/
│   ├── screenshots/          # Primary portfolio evidence (JPG)
│   │   ├── 01_shift_overview.jpg
│   │   ├── 02_alert_triage.jpg
│   │   ├── 03_identity_endpoint.jpg
│   │   └── 04_network_threats.jpg
│   ├── 01_shift_overview.xml # Optional Splunk import
│   ├── 02_alert_triage.xml
│   ├── 03_identity_endpoint.xml
│   └── 04_network_threats.xml
├── detections/
│   ├── 01_authentication_failure_burst.spl
│   ├── ...
│   └── 15_security_log_cleared.spl
├── docs/
│   ├── analyst_shift_log.md
│   ├── detection_catalog.md
│   ├── triage_playbook.md
│   ├── tuning_log.md
│   ├── data_dictionary.md
│   ├── expected_detection_validation.md
│   └── project_validation.md
└── splunk_app/
    └── default/
        ├── app.conf
        └── savedsearches.conf
```

## Environment

- Splunk Enterprise (local or lab instance) — optional if you only need portfolio screenshots + SPL review
- Splunk Search & Reporting with Classic Simple XML dashboard support (for XML import)
- Synthetic CSV telemetry supplied in `data/`

The searches use a common index name, `soc_lab`, and normalized fields in the sample CSV. Change the index or field names if your ingestion configuration differs.

## Load the sample data

1. In Splunk, create an index named `soc_lab`.
2. Select **Add Data → Upload**, and upload `data/soc_shift_events.csv`.
3. Set the sourcetype to `soc:shift:csv` (or configure CSV header extraction).
4. Set the event timestamp field to `_time` if your upload workflow does not automatically recognize it. The sample timestamps cover **2026-11-18 09:00–15:00**. They are timezone-naive lab timestamps; treat them as the shift’s local lab time.
5. Confirm ingestion with:

```spl
index=soc_lab sourcetype=soc:shift:csv
| stats count min(_time) AS first_event max(_time) AS last_event
```

If the upload wizard does not parse `_time` as a timestamp, configure `TIME_FORMAT = %Y-%m-%dT%H:%M:%S` and `TIME_PREFIX` for the CSV field, or use a timestamp field extraction appropriate to your Splunk version.

## Detection content

The 15 searches are in `detections/`. They cover authentication anomalies, account and group changes, suspicious process execution, persistence, credential access, DNS and network behavior, phishing-related activity, lateral movement, and log tampering. Each detection includes a purpose, key fields, triage guidance, tuning considerations, and MITRE ATT&CK mapping in `docs/detection_catalog.md` and `docs/expected_detection_validation.md`.

The same searches are represented as saved searches in `splunk_app/default/savedsearches.conf`. Review the SPL and adapt thresholds and exclusions to the telemetry and baseline of your own lab before enabling alert actions.

## Four operational dashboards

Portfolio evidence is the **dashboard screenshots** under `dashboards/screenshots/`. They illustrate the four operational views used during the synthetic shift. Simple XML remains available for optional import into a Splunk instance.

### 1. Shift Overview

![Shift Overview](dashboards/screenshots/01_shift_overview.jpg)

High-level activity: event volume by hour, severity distribution, top hosts, and shift summary stats.

### 2. Alert Triage

![Alert Triage](dashboards/screenshots/02_alert_triage.jpg)

Prioritized high/critical events and ticket-oriented queue context.

### 3. Identity & Endpoint

![Identity and Endpoint](dashboards/screenshots/03_identity_endpoint.jpg)

Authentication failures, privileged group changes, and suspicious process activity (e.g. encoded PowerShell, certutil).

### 4. Network Threats

![Network Threats](dashboards/screenshots/04_network_threats.jpg)

Rare DNS, outbound transfer patterns, scanning indicators, and phishing-related network signals.

### Optional XML import

If you run Splunk locally, the matching Simple XML files still live in `dashboards/`. Import through the dashboard management UI or place XML under an app’s `local/data/ui/views/` directory. Panels target `index=soc_lab` and the normalized sample fields.

> Screenshots are illustrative renders of the intended operational layout for portfolio review. Live charts in your Splunk instance will reflect whatever data you have ingested.

## Six-hour shift workflow

Use `docs/analyst_shift_log.md` as the operational record. The simulation is divided into six one-hour blocks: queue review, identity investigation, endpoint investigation, network investigation, correlation and tuning, and handoff. `docs/triage_playbook.md` defines a consistent validation and escalation process.

For each alert, record: detection name, event time, affected asset and identity, supporting evidence, disposition (true positive, benign positive, false positive, or inconclusive), severity, escalation decision, and follow-up action.

## False-positive tuning

The lab includes benign activity intended to exercise analyst judgment, including an approved vulnerability scanner and a managed patch script. `docs/tuning_log.md` records the rationale for proposed exclusions. Do not suppress an alert solely because an event matches a familiar process name or source; validate ownership, scope, timing, and expected behavior.

## Validation and limitations

- The dataset is synthetic and intentionally small; it is suitable for demonstrating workflow, not measuring real-world detection efficacy.
- Some detections are scenario-oriented and may require field adjustments depending on the Splunk ingestion method and CIM normalization.
- ATT&CK mappings identify the behavior represented by the simulation; they do not prove that a real adversary used the technique.
- Dashboard screenshots are portfolio illustrations; XML/saved searches should be validated against the Splunk Enterprise version used if you import them.
- No SOAR automation, external threat-intelligence enrichment, or production alert delivery is implemented.

## Skills demonstrated

Splunk SPL · SIEM alert triage · MITRE ATT&CK · Windows event analysis · Sysmon telemetry · identity monitoring · network security monitoring · false-positive analysis · operational documentation · dashboard design.

## Disclaimer

All users, hosts, IP activity, domains, events, and incident references in this lab are synthetic. Reserved documentation IP ranges and `.example` domains are used. Do not treat this dataset as evidence of actual compromise or production security incidents.
