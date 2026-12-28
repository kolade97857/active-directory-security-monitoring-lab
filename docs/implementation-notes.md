# Implementation notes

This document records the implemented lab state and key configuration references. It is not a production deployment guide.

## 1. Active Directory

- Forest/domain: `corp.local`
- NetBIOS: `CORP`
- Domain controller: `AD-DC01.corp.local` (`192.168.56.10`)
- Workstation: `AD-WS01.corp.local` (`192.168.56.112`)
- OUs: `Corp-Users`, `Corp-Groups`, `Corp-Workstations`
- Users: `alice.smith` (Alice Smith), `bob.jones` (Bob Jones)
- Groups: `GG-SOC-Analysts`, `GG-WEF-Event-Sources`
- Alice Smith was a member of `GG-SOC-Analysts`; `AD-WS01$` was added to `GG-WEF-Event-Sources`.

## 2. Audit policy

Workstation security baseline included firewall profiles enabled and logon auditing. Domain controller authentication auditing included:

```powershell
auditpol /get /subcategory:"Kerberos Authentication Service"
auditpol /get /subcategory:"Credential Validation"
```

The recorded results were **Success and Failure** for both subcategories.

## 3. WEF client configuration

The workstation GPO set the Subscription Manager value:

```text
server=http://AD-DC01.corp.local:5985/wsman/SubscriptionManager/WEC,Refresh=60
```

Network Service was added to the local Event Log Readers group on AD-WS01:

```cmd
net localgroup "Event Log Readers" "NT AUTHORITY\NETWORK SERVICE" /add
```

Useful validation commands captured during the lab:

```powershell
Get-Service Wecsvc,WinRM | Format-Table Name,Status,StartType
winrm enumerate winrm/config/listener
Test-WSMan AD-DC01.corp.local
Test-NetConnection AD-DC01.corp.local -Port 5985
```

## 4. Collector and subscription

- WEC and WinRM services were running on AD-DC01.
- Subscription name: `ADWS01-Security-Events`.
- Subscription type: Source-initiated.
- Destination: `ForwardedEvents`.
- Transport: HTTP.
- Final event filter: 4624, 4625 and 4648 from Security.
- Final validation command:

```powershell
wecutil gr ADWS01-Security-Events
```

The final validation screenshot showed subscription and source runtime `Active`, with `LastError: 0`. Earlier screenshots document WEF troubleshooting and intermediate failures; they are retained in the evidence archive but are not the final state.

## 5. Splunk Universal Forwarder

The Domain Controller Universal Forwarder was configured with Windows Event Log inputs for Security, System and ForwardedEvents. Example input/output stanzas are in `config/`. The receiver endpoint was the Dell host `192.168.56.1:9997`. The TCP connectivity test from AD-DC01 succeeded.

## 6. Splunk objects

The project saved these reports:

- `DET - Multiple Failed Logins (Event 4625)`
- `DET - Explicit Credential Usage (Event 4648)`
- `DET - Kerberos Authentication Failures (Event 4771)`
- `DET - Successful Logons (Event 4624)`
- `RPT - Authentication Event Summary`

Dashboard: `AD SOC Monitoring Dashboard`, with four detailed table panels and one authentication-summary column chart.

## 7. Security boundaries

The WEF test used HTTP/5985 and an isolated host-only network. The account lockout threshold was 0. These choices were made in a controlled lab so authentication tests could be repeated without locking the test user. They require security review and hardening before any real environment use.
