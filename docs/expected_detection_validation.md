# Expected Detection Validation

Use this checklist after importing the sample CSV and running each SPL search. These are scenario expectations based on the synthetic source records, not measured Splunk execution results. Confirm the actual result set in your Splunk instance and record any differences.

| Detection | Expected scenario evidence |
|---|---|
| 01 Authentication failure burst | 12 failures from `198.51.100.77` against `administrator` on `srv-app-02` within a five-minute bucket. |
| 02 Successful authentication after failures | A successful logon from the same source, account, and host follows the failure burst. |
| 03 Privileged group change | Event ID 4728 indicates a group membership addition. |
| 04 Unexpected account creation | Event ID 4720 indicates account creation. |
| 05 Encoded PowerShell | PowerShell with an encoded-command argument is spawned by `winword.exe`. |
| 06 Certutil remote retrieval | `certutil.exe` uses URL cache and remote retrieval flags. |
| 07 Scheduled task creation | A scheduled task references an executable under `ProgramData`. |
| 08 Service installation | A service is installed with a binary path under `ProgramData`. |
| 09 Potential LSASS access | Process command line references `comsvcs`, `MiniDump`, and LSASS-related activity. |
| 10 Repeated low-prevalence DNS | The same synthetic `.example` domain is queried repeatedly from a limited number of hosts. |
| 11 Large outbound transfer | The file server produces a large synthetic outbound transfer; verify whether it is expected backup activity before disposition. |
| 12 Network scanning | The approved scanner contacts more than ten distinct internal destinations; this is a deliberate tuning exercise. |
| 13 Phishing delivery | A simulated credential-lure email is delivered with a lookalike sign-in URL. |
| 14 Multi-host RDP-style logons | The same source and account authenticate successfully to three hosts. Validate logon type before concluding RDP use. |
| 15 Security log clearing | Event ID 1102 indicates the Security audit log was cleared. |

**Important:** The synthetic normalized events do not include every native Windows field needed to prove the underlying technique. For example, event ID 4624 alone does not establish RDP; validate Logon Type 10 in a production-quality Windows dataset. The corresponding detection is therefore a multi-host logon pattern requiring further validation, not definitive proof of RDP lateral movement.
