# Dashboard manifest

Dashboard name: `AD SOC Monitoring Dashboard`  
Dashboard mode: Splunk Dashboard Studio  
Global time range shown in screenshots: Last 24 hours

| Panel | Visualization | Data source / report |
|---|---|---|
| Authentication Activity Overview | Column chart | `RPT - Authentication Event Summary` |
| Multiple Failed Login Attempts (4625) | Table | `DET - Multiple Failed Logins (Event 4625)` |
| Explicit Credential Usage (4648) | Table | `DET - Explicit Credential Usage (Event 4648)` |
| Kerberos Authentication Failures (4771) | Table | `DET - Kerberos Authentication Failures (Event 4771)` |
| Successful Logons (4624) | Table | `DET - Successful Logons (Event 4624)` |

The five panels and the overview chart were captured in the `evidence/highlights/` folder. Splunk Free was used, so the dashboard contains saved-search-backed visualisations but does not provide native scheduled alerting in this installation.
