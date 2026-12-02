# False-Positive Tuning Log

Tuning is evidence-driven. The examples below identify known benign patterns in the synthetic dataset and propose narrowly scoped tuning. Apply exclusions only after validating ownership, scope, and change authorization.

| Pattern | Initial concern | Context to validate | Proposed tuning | Guardrail |
|---|---|---|---|---|
| `scanner-01` / `svc_vulnscan` | Network scan detection (T1046) | Approved scanner inventory, scan window, target scope, change ticket | Exclude the known scanner identity only during approved scan windows, or tag the event as authorized scanning. | Do not exclude all scanning sources or all IT assets. |
| `svc_patch` from `10.20.1.12` | PowerShell execution | Managed patch host, approved script path, signed script, maintenance record | Add a narrow exception for the validated host + service account + script path combination. | Alert if any attribute changes or execution occurs outside the approved window. |
| `svc_backup` large transfer | Potential outbound data movement | Backup destination, expected schedule, transfer volume baseline | Create a separate backup-behavior baseline after destination ownership is verified. | Do not globally raise the byte threshold to hide unusual transfers. |

## Tuning validation checklist

1. Capture the original alert and triggering events.
2. Confirm the business owner and approved behavior.
3. Scope the exception to the smallest reliable set of fields.
4. Re-run the detection over both the event window and a representative baseline.
5. Confirm the tuning does not suppress the simulated malicious example.
6. Record approver, rationale, review date, and rollback condition.

No tuning change should be considered production-approved based solely on this synthetic exercise.
