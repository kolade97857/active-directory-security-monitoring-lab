# Known limitations and production considerations

## Splunk Free licence

The environment used Splunk Enterprise under the Free licence. Native alerting/scheduled alerts were not available in this licence state. The project therefore demonstrates saved SPL reports and a Dashboard Studio dashboard, **not a native automated Splunk alert pipeline**. The alert menu issue was a licence limitation, not a failure of the SPL searches.

## Five-minute detection semantics

The validated Event 4625 report uses `bin _time span=5m`, which groups events into fixed five-minute buckets. Depending on when the events occur, a threshold crossing can be split across adjacent buckets. For a production detector, test a true sliding-window approach and schedule cadence using an alert-capable platform/licence.

## WEF transport

The lab used WinRM HTTP/TCP 5985 on a host-only network. Production deployments should assess HTTPS/TCP 5986, Kerberos constraints, certificates, firewall source restrictions, collector sizing, event latency, and subscription source security.

## Domain account policy

The recorded domain password policy had lockout threshold 0 (lockout disabled). This was convenient for isolated testing but should not be copied into a production baseline without explicit risk approval.

## Data quality and context

Event IDs are signals, not verdicts. 4648 can reflect legitimate administrative or service activity; 4624 contains normal service logons (for example Logon Type 5); 4771 error 0x18 indicates failed Kerberos pre-authentication but requires context and correlation. Validate identities, endpoints, event fields, time synchronisation and business context before declaring an incident.

## Host resources

The Dell host experienced Splunk search-dispatch free-space enforcement at the 5,000 MB minimum. The host later had 5.88 GB free and searches resumed. Keep additional free disk headroom for dispatch and indexing, and monitor the host disk before extending this lab.
