# Day 06 · Forward and Reverse Lookup Zones

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## Forward and Reverse Lookup Zones

> Goal • Make DNS01 authoritative for office.test. Build the name first, then add a separate reverse path. Use TEST01 to verify both.

### Required • file-backed primary

1. On DNS01 open Server Manager > Tools > DNS. Expand DNS01. Right-click Forward Lookup Zones > New Zone > Next. Select Primary zone. Leave Store the zone in Active Directory clear if shown. A workgroup server stores this zone in a file.

2. Select Next. Enter office.test as Zone name. Select Next > Create a new file with this file name. Accept office.test.dns. On Dynamic Update choose Do not allow dynamic updates. Select Next, check the summary and Finish.

**Illustration · New Zone Wizard · DNS01**

| Selection | Value |
|---|---|
| Zone type | Primary · file backed |
| Zone name | office.test |
| Dynamic Update | Do not allow dynamic updates |

3. Expand Forward Lookup Zones > office.test. Expect SOA and NS even before adding a host. Right-click the zone > Properties > Start of Authority (SOA). Note the primary name, serial, refresh, retry and expiry. On Name Servers inspect the listed host. Cancel without changing timers.

### PowerShell alternative and independent check

```powershell
Add-DnsServerPrimaryZone -Name office.test -ZoneFile office.test.dns -DynamicUpdate None
```

```powershell
Get-DnsServerZone -Name office.test
```

```powershell
Resolve-DnsName office.test -Type SOA -Server 192.168.50.30
```

The creation line names the zone and file and disables automatic writes. Run it only instead of steps 1–2. The second command should report Primary with IsDsIntegrated false. The last asks DNS01 directly for zone authority data. A timeout points to reachability or service issues. An absent zone suggests the wrong server or wizard selection.

> Keep the zone for the remaining lessons. If a name was mistyped, first confirm it is your new empty zone. Only then right-click that zone > Delete and recreate it. Never delete a populated zone to fix a single record.

## Give a host a second name

> Required • In DNS01 > Forward Lookup Zones > office.test create real DNS data for a fictional file server. No FS01 guest is needed.

1. Right-click office.test > New Host (A or AAAA). Enter dns01 in Name and 192.168.50.30 in IP address. Leave Create associated pointer (PTR) record clear until the reverse zone exists. Select Add Host > OK.

2. In the same dialog enter fs01 and 192.168.50.40. Select Add Host > OK > Done. Enter only the short label here. The console appends office.test.

3. Right-click office.test > New Alias (CNAME). Enter files as Alias name. In Fully qualified domain name for target host enter fs01.office.test. including the final dot. Check the preview and select OK.

**Illustration · New Alias · DNS01**

| Selection | Value |
|---|---|
| Alias name | files |
| Full name | files.office.test |
| Target host | fs01.office.test. |

### Verify the two links from TEST01

```powershell
nslookup fs01.office.test 192.168.50.30
```

```powershell
Resolve-DnsName files.office.test -Type A -Server 192.168.50.30
```

Expect .40 for fs01 and an alias chain ending at .40 for files. The first server address printed by nslookup identifies the resolver, not the host. An Unknown resolver label can mean its own PTR is missing.

### PowerShell alternative • DNS01

```powershell
Add-DnsServerResourceRecordA -ZoneName office.test -Name fs01 -IPv4Address 192.168.50.40
```

The zone and short name identify the owner. IPv4Address supplies the answer. This replaces only the fs01 creation step. Do not run it after the GUI step.

> If the direct name works but the alias fails, open files > Properties and check for a doubled suffix. To undo, delete only the alias and then the test host in DNS Manager. Keep both for later exercises.

## Build the return path

> Required • On DNS01 use the same subnet as the practice guests. A reverse lookup is a new question, not a search through every A record.

1. Open DNS Manager > DNS01. Right-click Reverse Lookup Zones > New Zone > Next > Primary zone > Next. Choose IPv4 Reverse Lookup Zone > Next.

2. In Network ID enter 192.168.50 in normal order. Verify the preview below. Choose Next, create the proposed new zone file, then Next > Do not allow dynamic updates > Next > Finish.

**Illustration · New Zone Wizard · reverse lookup**

| Selection | Value |
|---|---|
| Network ID | 192.168.50 |
| Generated zone | 50.168.192.in-addr.arpa |
| Host portion for FS01 | 40 |

3. Right-click 50.168.192.in-addr.arpa > New Pointer (PTR). Complete Host IP Address with 40 so the full address reads 192.168.50.40. Set Host name to fs01.office.test. and choose OK. Repeat for 30 and dns01.office.test.

**192.168.50.40 → 40.50.168.192.in-addr.arpa → fs01.office.test**

The reversed network octets name the /24 zone. The remaining octet identifies its record. Other subnet sizes can require a different design.

### Verify from TEST01

```powershell
nslookup 192.168.50.40 192.168.50.30
```

```powershell
nslookup dns01.office.test 192.168.50.30
```

```powershell
nslookup 192.168.50.30 192.168.50.30
```

Expect fs01.office.test, then .30, then dns01.office.test. If forward works alone, check the zone spelling and the PTR owner, not the alias. To undo, remove just the new pointers. Do not assume editing an A record updates a manually created PTR.

> Check 06 — If FS01 moves, which records need review? Explain why the files alias can usually stay untouched.

## Add IPv6, mail and text records

> Practice • DNS01, existing office.test. These examples publish data only. They do not enable IPv6 routing, deliver mail or prove ownership of a real domain.

1. Open Server Manager > Tools > DNS > DNS01 > Forward Lookup Zones. Right-click office.test > New Host (A or AAAA). Enter v6demo and 2001:db8::40. Leave PTR clear. Choose Add Host > OK > Done. This IPv6 prefix is reserved for documentation.

2. Repeat New Host for mail and 192.168.50.41, a reserved example with no guest. Right-click office.test > New Mail Exchanger (MX). Leave Host or child domain blank to cover office.test. Enter mail.office.test. as the mail server FQDN, set priority 10 and select OK.

**Illustration · New Mail Exchanger · office.test**

| Selection | Value |
|---|---|
| Host or child domain | Leave blank |
| Mail server | mail.office.test. |
| Priority | 10 · lower is preferred |

3. Right-click office.test > Other New Records > Text (TXT) > Create Record. In Record name enter notice. In Text enter training-only without extra quotes. Choose OK > Done.

### Verify from TEST01 using its configured DNS01

```powershell
Resolve-DnsName v6demo.office.test -Type AAAA -DnsOnly
```

```powershell
Resolve-DnsName office.test -Type MX -DnsOnly
```

```powershell
Resolve-DnsName mail.office.test -Type A -DnsOnly
```

```powershell
Resolve-DnsName notice.office.test -Type TXT -DnsOnly
```

Read the requested type in each answer. Expect the IPv6 value, preference 10 with the mail host, .41 and the text string. The DNS-only switch avoids other name-resolution methods. Asking for MX at mail.office.test would check the wrong owner.

> If a type is missing, refresh the console and inspect the owner column. To clean up, remove the test MX before its host, then notice and v6demo. Never remove system-created SOA or NS records.

## Publish a service and inspect its authority

> Practice • Show where a service would listen without installing one. Use DNS01 and the existing fs01 A record.

1. In DNS Manager right-click office.test > Other New Records > Service Location (SRV) > Create Record. Enter _demo for Service and _tcp for Protocol. Use priority 0, weight 10, port 8443 and host offering this service fs01.office.test. Choose OK > Done.

**Illustration · Service Location · SRV**

| Selection | Value |
|---|---|
| Service and protocol | _demo  /  _tcp |
| Priority, weight, port | 0  /  10  /  8443 |
| Host offering service | fs01.office.test. |

2. On TEST01 request the exact service name. Then resolve the returned target separately. TCP carries a connection. UDP sends separate messages without setting one up. A port is the numbered endpoint an application uses on a host.

```powershell
Resolve-DnsName _demo._tcp.office.test -Type SRV -DnsOnly
```

```powershell
Resolve-DnsName fs01.office.test -Type A -DnsOnly
```

3. Expect the target and port above, then .40. A connection to .40 is not expected. If you receive no SRV answer, check both underscores and the selected protocol. Remove only the _demo entry under _tcp to undo.

### Compare the zone’s own records

```powershell
Resolve-DnsName office.test -Type NS -Server 192.168.50.30
```

```powershell
Resolve-DnsName office.test -Type SOA -Server 192.168.50.30
```

NS lists authorities. SOA identifies the source and version. Refresh controls the normal secondary check interval, retry is the wait after failure and expiry limits how long an isolated secondary can keep serving data. A workgroup server’s default name may be single-label. Check its actual NS value before using it for a referral.

> Inspect the SOA serial in DNS Manager before and after a test edit. A higher serial signals a newer version. It cannot prove a secondary already fetched it.
