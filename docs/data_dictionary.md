# Data Dictionary

The CSV uses a normalized, synthetic schema so that the SPL examples can be reviewed consistently. Field availability in a real Splunk deployment depends on parsing and field extraction configuration.

| Field | Description |
|---|---|
| `_time` | ISO-8601 event timestamp; set as Splunk event time during ingestion. |
| `sourcetype` | Simulated source category, such as Windows Security, Sysmon, DNS, network, or email. |
| `event_type` | Normalized event family used by the example searches. |
| `host`, `user` | Reporting endpoint/server and associated account. |
| `src_ip`, `dest_ip` | Source and destination addresses. |
| `action` | Normalized outcome such as failure, success, created, installed, or allowed. |
| `event_id` | Windows event identifier when applicable. |
| `process_name`, `parent_process`, `command_line` | Process context from synthetic endpoint events. |
| `dns_query`, `url` | DNS query and URL fields where relevant. |
| `bytes_out` | Synthetic outbound byte count. |
| `severity`, `asset_criticality`, `department` | Context fields for triage prioritization. |
| `ticket_id`, `notes` | Simulated case reference and analyst context. |

All identities, hostnames, domains, and event records are fictional. IPs use documentation ranges where external addresses are shown.
