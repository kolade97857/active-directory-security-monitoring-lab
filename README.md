# Active Directory Security Monitoring & Detection Lab

A hands-on Active Directory monitoring lab built with Windows Server 2025, a Windows 11 domain client, Windows Event Forwarding (WEF), Splunk Universal Forwarder, and Splunk Enterprise. The project demonstrates how workstation and domain-controller authentication telemetry can be centrally collected, searched, investigated, and presented in a small SOC-style dashboard.

> **Lab note:** This is an isolated, educational VirtualBox environment. The domain, accounts, addresses, and test activity are lab artifacts. The dashboard and searches are demonstrated with captured lab data. Splunk was running under the **Free licence**, so native scheduled alerting was not available; the project uses saved reports/searches and a dashboard instead.

## At a glance

- **Domain:** `corp.local` (NetBIOS: `CORP`)
- **Domain controller:** `AD-DC01.corp.local` — `192.168.56.10`
- **Windows client:** `AD-WS01.corp.local` — `192.168.56.112`
- **Splunk host:** Dell Windows host — `192.168.56.1`
- **Lab network:** VirtualBox host-only network `192.168.56.0/24`
- **WEF:** Source-initiated subscription, collector destination `ForwardedEvents`, WinRM HTTP/TCP 5985
- **Splunk receiver:** TCP 9997
- **Main event IDs:** 4624, 4625, 4648, 4771 (with 4776 observed during validation)

## Project outcomes

1. Built an AD DS forest and DNS domain named `corp.local`.
2. Created organisational units for users, groups, and workstations; created the lab users and SOC group.
3. Joined `AD-WS01` to the domain and applied workstation security and WEF Group Policy settings.
4. Enabled relevant authentication auditing and configured Windows Event Forwarding from the workstation to the domain controller.
5. Installed/configured the Splunk Universal Forwarder on the domain controller and forwarded Windows Event Log data to Splunk Enterprise.
6. Validated four authentication-focused searches and assembled a five-panel Dashboard Studio dashboard.

## Architecture

![Network topology](architecture/network-topology.svg)

The logical flow is:

```mermaid
flowchart LR
  W[AD-WS01\nWindows 11\n192.168.56.112] -->|WEF / WinRM\nHTTP TCP 5985| DC[AD-DC01\nWindows Server 2025\n192.168.56.10]
  DC -->|Splunk Universal Forwarder\nTCP 9997| S[Splunk Enterprise\nDell host\n192.168.56.1]
  W -.->|Security events\n4624 / 4625 / 4648| DC
  DC -.->|Local Security log\n4771 / 4776| S
```

See [architecture/](architecture/) for the SVG and [docs/architecture-and-data-flow.md](docs/architecture-and-data-flow.md) for the component and port details.

## Environment inventory

| Component | Configuration |
|---|---|
| Domain controller | Windows Server 2025 Evaluation, Desktop Experience; AD DS + DNS |
| Domain | `corp.local`; NetBIOS `CORP` |
| Workstation | Windows 11 Enterprise Evaluation, 64-bit (Build 26300 shown in system information) |
| Virtualisation | Oracle VirtualBox; host-only lab network |
| WEF collector | Windows Event Collector service (`Wecsvc`) on AD-DC01 |
| WEF transport | WinRM HTTP listener on TCP 5985 (lab-only configuration) |
| Universal Forwarder | Installed on AD-DC01; Windows Event Log inputs for Security, System and ForwardedEvents |
| Splunk Enterprise | Windows host at `192.168.56.1`; receiving port TCP 9997; Free licence |

Version strings above reflect the lab screenshots and session notes. Re-check installed build numbers before reproducing the environment, because evaluation images and product builds change over time.

## Active Directory structure

The lab domain contains these OUs:

- `Corp-Users` — `alice.smith` (Alice Smith) and `bob.jones` (Bob Jones)
- `Corp-Groups` — `GG-SOC-Analysts` and `GG-WEF-Event-Sources`
- `Corp-Workstations` — computer object for `AD-WS01`

`alice.smith` was added to `GG-SOC-Analysts`. The workstation computer account `AD-WS01$` was added to `GG-WEF-Event-Sources`. The final WEF subscription's displayed source authorization was based on the Domain Computers and Network Service security principals; the custom `GG-WEF-Event-Sources` group was created but was **not shown as the effective subscription ACL** in the final `wecutil` output. Do not describe that custom group as enforcing the active subscription's source allow-list.

## Group Policy and auditing

| GPO / policy | Scope | Recorded configuration |
|---|---|---|
| `GPO-Workstation-Security-Baseline` | `Corp-Workstations` | Windows Defender Firewall enabled for Domain, Private and Public profiles; Logon auditing Success and Failure |
| `GPO-Workstation-WEF-Client` | `Corp-Workstations` | Subscription Manager registry value points to `http://AD-DC01.corp.local:5985/wsman/SubscriptionManager/WEC,Refresh=60` |
| `GPO-DomainController-Authentication-Auditing` | Domain Controllers OU | Credential Validation and Kerberos Authentication Service auditing set to Success and Failure |

On AD-WS01, `NT AUTHORITY\\NETWORK SERVICE` was added to the local **Event Log Readers** group for event collection access. Screenshots show `gpresult` confirming the workstation security and WEF client policies were applied.

## WEF configuration

- Subscription name: `ADWS01-Security-Events`
- Subscription type: Source-initiated
- Source: `AD-WS01.corp.local`
- Destination log: `ForwardedEvents`
- Transport: HTTP / WinRM TCP 5985
- Selected workstation Security events: **4624, 4625, 4648**
- Subscription Manager refresh interval: 60 seconds
- Final validation screenshot: subscription runtime `Active`, source runtime `Active`, `LastError: 0`

The final WEF query is provided in [`config/wef-security-event-query.xml`](config/wef-security-event-query.xml). Earlier screenshots show intermediate subscription filters and communication errors; the final working filter and Active/LastError 0 state are documented here.

## Splunk collection

The domain controller Universal Forwarder was configured to send to `192.168.56.1:9997`. The Windows Event Log inputs monitored:

- `Security`
- `System`
- `ForwardedEvents`

The example configuration files are in [`config/`](config/). They are reference copies for the lab; review paths, index names, and collection settings before reusing them. No credentials or passwords are included.

## Detection engineering

Four saved searches/reports were built and validated in Splunk. A fifth report powers the authentication summary chart.

| File | Event ID | Detection / monitoring purpose | Saved Splunk object |
|---|---:|---|---|
| [01_multiple_failed_logons_4625.spl](detection-rules/01_multiple_failed_logons_4625.spl) | 4625 | Count failed logons per source, domain and target account in five-minute time buckets; flag buckets with 3+ | `DET - Multiple Failed Logins (Event 4625)` |
| [02_explicit_credential_usage_4648.spl](detection-rules/02_explicit_credential_usage_4648.spl) | 4648 | Review subject account, target account, process and target server | `DET - Explicit Credential Usage (Event 4648)` |
| [03_kerberos_preauth_failures_4771.spl](detection-rules/03_kerberos_preauth_failures_4771.spl) | 4771 | Review Kerberos pre-authentication failures, account, source address and status | `DET - Kerberos Authentication Failures (Event 4771)` |
| [04_successful_logons_4624.spl](detection-rules/04_successful_logons_4624.spl) | 4624 | Review successful logons and logon type | `DET - Successful Logons (Event 4624)` |
| [05_authentication_event_summary.spl](detection-rules/05_authentication_event_summary.spl) | 4624/4625/4648/4771 | Count and group the four event categories for the overview chart | `RPT - Authentication Event Summary` |

### Important detection-window detail

The validated 4625 query uses `bin _time span=5m`. This creates **fixed five-minute time buckets**, not a continuously sliding five-minute window. The test produced three events in one bucket and satisfied the `failed_attempts >= 3` condition. For production use, tune the search to the organisation's desired sliding-window semantics and scheduling model, and test boundary behaviour before enabling response automation.

## Validation results

The following results were observed during the recorded test session (27 December 2026):

| Validation | Observed result |
|---|---|
| WEF subscription | Runtime `Active`; source `AD-WS01.corp.local` `Active`; `LastError: 0` |
| WEF event delivery | Events 4624, 4625 and 4648 from AD-WS01 visible in AD-DC01 `ForwardedEvents.evtx` |
| Splunk receiver reachability | TCP 9997 test from AD-DC01 succeeded |
| Splunk event ingestion | ForwardedEvents indexed and searchable in Splunk under host `AD-DC01` |
| Event 4625 test | Three intentionally failed Alice logons observed within about 62 seconds; Splunk returned `failed_attempts=3` in one five-minute bucket |
| Event 4648 test | Explicit-credential event for `alice.smith` appeared in WEF and Splunk; the subject account was Administrator in the captured `runas` test |
| Event 4771 test | Four Kerberos pre-authentication failures for `alice.smith`; source `192.168.56.112` (IPv4-mapped IPv6 form in the XML); failure code `0x18` |
| Event 4624 | Successful logon events searchable; many displayed rows were SYSTEM service logons (Logon Type 5), with other Administrator logon types also observed |
| Event 4776 | A credential-validation event for Administrator with status `0x0` was observed during earlier testing |

At one 24-hour summary-search snapshot, Splunk displayed **407 matching events**: 363 successful logons (4624), 36 explicit-credential events (4648), 4 failed logons (4625), and 4 Kerberos failures (4771). These are historical counts from that search window, not a live or permanent baseline and not 407 confirmed incidents.

## Dashboard

The saved Dashboard Studio object is named **AD SOC Monitoring Dashboard** and contains five panels:

1. Authentication Activity Overview (column chart)
2. Multiple Failed Login Attempts (4625)
3. Explicit Credential Usage (4648)
4. Kerberos Authentication Failures (4771)
5. Successful Logons (4624)

Curated dashboard evidence is in [`evidence/highlights/`](evidence/highlights/). The complete deduplicated screenshot archive is in [`evidence/archive/`](evidence/archive/).

## Splunk Free licence limitation

Splunk was running under the **Free licence** in this lab. Native scheduled alerting was unavailable, so this project does **not** claim to have implemented or tested a native Splunk alert. The searches were saved as reports and brought together in a Dashboard Studio dashboard. A production extension could use an eligible Splunk licence or a separately approved alerting/automation platform.

## Security observations and recommendations

- The domain's default password policy query showed `LockoutThreshold = 0`, meaning account lockout was disabled at the time of testing. This made the controlled test possible but is not a recommended production default. Select a threshold and lockout duration through an organisation-approved policy and evaluate denial-of-service risks.
- WEF was configured over HTTP/TCP 5985 in an isolated host-only lab. For production, use HTTPS/TCP 5986 where feasible, secure WinRM authentication, and restrict inbound firewall rules to approved collector/source addresses.
- The test firewall evidence showed a Windows Remote Management inbound rule with a broad remote-address scope in one configuration output. Tighten this to the minimum required source subnets/hosts in a real deployment.
- Treat Event 4648 as investigative context, not proof of compromise. Windows services, scheduled tasks and administrative tools can legitimately use explicit credentials.
- Interpret Event 4624 with `LogonType`, account context, source address and process; service logons (type 5) are common and are not inherently suspicious.
- Keep the lab isolated, use non-production accounts, and never reuse real domain credentials in screenshots or test commands.

## Repository layout

```text
.
├── README.md
├── architecture/
│   └── network-topology.svg
├── config/
│   ├── splunk-inputs.conf.example
│   ├── splunk-outputs.conf.example
│   ├── wef-client-subscription-manager.txt
│   └── wef-security-event-query.xml
├── detection-rules/
│   ├── 01_multiple_failed_logons_4625.spl
│   ├── 02_explicit_credential_usage_4648.spl
│   ├── 03_kerberos_preauth_failures_4771.spl
│   ├── 04_successful_logons_4624.spl
│   └── 05_authentication_event_summary.spl
├── docs/
└── evidence/
    ├── highlights/
    ├── archive/
    └── evidence-index.csv
```

## Reproduction outline

1. Create an isolated host-only VirtualBox network and deploy AD-DC01 and AD-WS01.
2. Install AD DS and DNS on AD-DC01, create `corp.local`, and join AD-WS01 to the domain.
3. Create the OUs, test user accounts and security groups.
4. Apply workstation and domain-controller audit GPOs; verify with `gpresult` and `auditpol`.
5. Configure WinRM/WEC and the WEF source-initiated subscription; verify `wecutil gr ADWS01-Security-Events` reports Active and LastError 0.
6. Configure the DC Universal Forwarder with Security, System and ForwardedEvents inputs and the Splunk receiver target.
7. Validate connectivity and search for the selected event IDs using the SPL files in `detection-rules/`.
8. Save the reports and assemble the dashboard panels.

For additional implementation detail, see [`docs/implementation-notes.md`](docs/implementation-notes.md), [`docs/test-results.md`](docs/test-results.md), and [`docs/known-limitations.md`](docs/known-limitations.md).

---

**Project type:** Educational SOC / Active Directory security monitoring lab  
**Environment:** VirtualBox host-only network  
**Evidence period:** November–December 2026

## Selected evidence

### Active Directory OUs

![Active Directory OUs](evidence/highlights/01-ad-organizational-units.png)

### Domain-controller authentication audit policy

![Domain-controller authentication audit policy](evidence/highlights/04-domain-controller-audit-policy.png)

### Final WEF subscription state

![Final WEF subscription state](evidence/highlights/06-wef-source-active.png)

### Three failed logons detected

![Three failed logons detected](evidence/highlights/09-splunk-failed-login-detection.png)

### Authentication summary chart

![Authentication summary chart](evidence/highlights/16-dashboard-authentication-summary.png)


## Additional selected evidence

### Explicit-credential event forwarded from the workstation

![Forwarded Event 4648](evidence/highlights/07-forwarded-explicit-credentials.png)

### Controlled failed-login test on the workstation

![Three local failed logons](evidence/highlights/08-client-three-failed-logons.png)

### Kerberos failure search results

![Kerberos 4771 search](evidence/highlights/11-splunk-kerberos-search.png)
