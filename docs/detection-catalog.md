# Detection catalogue

| Detection | Source | Important fields | Analyst interpretation |
|---|---|---|---|
| Multiple failed logons | Forwarded workstation Security / 4625 | `TargetUserName`, `TargetDomainName`, `Computer`, time bucket | Repeated failures for one account and source; verify user, device, source IP, and expected activity. Current saved search uses 3+ events per fixed 5-minute bucket. |
| Explicit credential usage | Forwarded workstation Security / 4648 | `SubjectUserName`, `TargetUserName`, `ProcessName`, `TargetServerName` | Reveals the account that initiated the request and the account whose credentials were supplied. Review approved admin tools, scheduled tasks, services and process context. |
| Kerberos pre-authentication failure | Domain Controller Security / 4771 | `TargetUserName`, `IpAddress`, `Status` | Repeated 0x18 failures may indicate wrong password attempts or password mismatch; correlate with 4625, account changes and source host. |
| Successful logon | Forwarded workstation Security / 4624 | `TargetUserName`, `TargetDomainName`, `LogonType`, `IpAddress` | Establishes successful authentication context. Interpret logon type and service/system accounts before triage. |

Event 4776 was also observed during testing but is not one of the four primary detections in this project.
