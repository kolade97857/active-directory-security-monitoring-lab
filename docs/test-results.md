# Test plan and observed results

All tests were run in the isolated lab during December 2026. The accounts and activity were test data.

| Test | Procedure / evidence | Expected observation | Observed result |
|---|---|---|---|
| Domain discovery | DNS SRV lookup and `nltest /dsgetdc:corp.local /force` | AD-DC01 discovered as domain controller | Successful; DC address `192.168.56.10` |
| Domain membership | `Get-CimInstance Win32_ComputerSystem` on AD-WS01 | Domain `corp.local`, `PartOfDomain=True` | Verified |
| WEF connectivity | `Test-NetConnection AD-DC01.corp.local -Port 5985`; `Test-WSMan` | WinRM endpoint reachable | Succeeded during final test |
| WEF runtime | `wecutil gr ADWS01-Security-Events` | Subscription/source Active, LastError 0 | Verified in final state screenshot |
| Splunk receiver | `Test-NetConnection 192.168.56.1 -Port 9997` from AD-DC01 | TCP test true | Succeeded |
| Forwarded 4624 | Inspect collector `ForwardedEvents.evtx` and Splunk search | Source computer AD-WS01, EventCode 4624 | Verified; many service logons (type 5) appeared |
| Explicit credentials 4648 | `runas /user:CORP\alice.smith cmd.exe`; inspect forwarded event | Event 4648 contains target account alice.smith | Verified in ForwardedEvents and Splunk |
| Failed logon 4625 | Controlled incorrect-password test for alice.smith | Local and forwarded Event 4625 | Verified locally, at collector, and in Splunk |
| Threshold aggregation | Three test failures at 13:42:25, 13:42:51, 13:43:27; SPL `bin _time span=5m` and threshold 3 | Result row with failed_attempts = 3 | Verified in Splunk |
| Kerberos 4771 | Query DC Security log for TargetUserName alice.smith | Event with failure code 0x18 and client 192.168.56.112 | Four events observed in Splunk snapshot |
| Authentication summary | Aggregate four event categories over last 24 hours | Four category rows / chart | 407 events in captured snapshot |

## Captured authentication summary snapshot

| Event ID | Category | Count |
|---:|---|---:|
| 4624 | Successful logons | 363 |
| 4648 | Explicit credential usage | 36 |
| 4625 | Failed logons | 4 |
| 4771 | Kerberos failures | 4 |
|  | **Total** | **407** |

Counts describe the time range selected in the captured search, not a permanent baseline. The four 4625 events in the 24-hour summary include one additional failed event outside the three-event detection bucket.

## Test safety note

The domain default password policy returned `LockoutThreshold = 0`, meaning account lockout was disabled at the time. The controlled test was carried out only against the lab test account. Do not repeat password-failure tests against production accounts. In a production domain, account lockout or smart lockout policy should be planned and tested before authentication simulations.
