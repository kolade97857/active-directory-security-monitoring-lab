# Architecture and data flow

## Nodes

| Node | Address | Function |
|---|---|---|
| Dell Windows host | `192.168.56.1` | Splunk Enterprise search head and TCP receiving endpoint (9997) |
| `AD-DC01.corp.local` | `192.168.56.10` | Windows Server 2025; AD DS, DNS, WEC, local Security/System logs, Splunk Universal Forwarder |
| `AD-WS01.corp.local` | `192.168.56.112` | Windows 11 domain client; audit policy, WEF source, test user activity |

All nodes used an isolated VirtualBox host-only network on `192.168.56.0/24`.

## Flows

1. **Client to collector:** AD-WS01 uses the Group Policy Subscription Manager value `http://AD-DC01.corp.local:5985/wsman/SubscriptionManager/WEC` to discover the collector. WinRM/WEC uses HTTP TCP 5985 in this lab. The source-initiated subscription sends selected events to the collector's `ForwardedEvents` log.
2. **Collector to Splunk:** The Splunk Universal Forwarder on AD-DC01 monitors the `ForwardedEvents`, `Security`, and `System` Windows Event Logs and forwards them to `192.168.56.1:9997`.
3. **Search and presentation:** Splunk searches parse Event IDs and selected `EventData` fields from XML-rendered events. Saved reports are displayed in Dashboard Studio.

## Event ownership

- 4624, 4625 and 4648 were generated on AD-WS01 and verified in the AD-DC01 `ForwardedEvents` log.
- 4771 is a domain-controller Kerberos pre-authentication failure event. It was searched from AD-DC01's local Security event stream.
- 4776 was observed on AD-DC01 during credential-validation testing but was not one of the four primary saved detection reports.

## Ports

| Port | Direction | Purpose |
|---:|---|---|
| TCP 5985 | AD-WS01 → AD-DC01 | WinRM / WEF HTTP transport (lab only) |
| TCP 9997 | AD-DC01 → Dell host | Splunk Universal Forwarder to Splunk receiver |
| TCP 53 | AD-WS01 → AD-DC01 | DNS |
| TCP 389 | AD-WS01 → AD-DC01 | LDAP / domain operations |

The DNS and LDAP tests shown in the evidence verified client connectivity to the domain controller. Additional AD services/ports are required in a full production domain deployment; this table lists the ports directly evidenced in the captured configuration/testing.
