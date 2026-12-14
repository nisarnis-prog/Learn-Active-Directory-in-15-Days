# Command reference

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

## Client tools

> Run on the named client. Use standard Windows PowerShell unless elevation is indicated. Type each shaded command as one line.

```powershell
nslookup files.office.test 192.168.50.30
```

The first argument is the question, the second selects a server. Look below the server banner for the alias and .40. Use -type=MX before office.test to request mail data.

```powershell
Resolve-DnsName fs01.office.test -Type A -Server 192.168.50.30 -DnsOnly
```

DnsClient module. Type selects IPv4, Server chooses DNS01 and DnsOnly suppresses fallback name protocols. Read Name, Type, TTL and IPAddress.

```powershell
ipconfig /all
```

Shows every adapter, DNS list and DHCP state. On TEST01 match .50 to DNS .30 on the connected adapter. Ignore disconnected interfaces.

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

DnsClient module. The family filter lists IPv4 resolvers per adapter. Check interface name and order, not just the first line.

```powershell
ipconfig /displaydns
```

Lists local cached records and remaining lifetime. A missing entry is not proof that the authoritative record is absent.

```powershell
ipconfig /flushdns
```

Elevated. Clears the PC resolver cache, including negative answers. Expect a success message. Requery immediately. It cannot repair source data.

## Registration and transport

> Run on the named client. Use standard Windows PowerShell unless elevation is indicated. Type each shaded command as one line.

```powershell
ipconfig /registerdns
```

Elevated, authorized static AD client only. Requests dynamic registration for eligible adapters. Success means initiated. Check logs and the direct A answer. Avoid DHCP-owned names.

```powershell
Test-NetConnection 192.168.50.30 -Port 53
```

NetTCPIP module. Port selects a TCP handshake. TcpTestSucceeded True proves neither an answer nor UDP connectivity.

```powershell
Resolve-DnsName fs01.office.test -Type A -Server 192.168.50.30 -TcpOnly
```

Force DNS over TCP from TEST01. Expect .40. Compare with ordinary resolution and transport evidence before drawing conclusions about UDP.

```powershell
nslookup -type=PTR 40.50.168.192.in-addr.arpa 192.168.50.30
```

Ask for the complete reverse owner. Expect fs01.office.test. A literal address instead of this owner also triggers a reverse lookup in nslookup.

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com 192.168.50.10
```

On CLIENT01, request LDAP service locations from DC01. Read the target and port 389. This does not send a locator ping.

## DNS server tools

> Run elevated on the intended DNS server with DNS management tools and the DnsServer module. Creation examples are alternatives, never repeat steps.

```powershell
Get-DnsServerZone -Name office.test
```

Filter local zones by name. On DNS01 expect a file primary. On DNS02 the result depends on the optional copy exercise.

```powershell
Get-DnsServerResourceRecord -ZoneName office.test -Name fs01
```

Filter the selected zone by owner. Inspect RecordType and RecordData for A and .40. Omitting Name lists the zone.

```powershell
Get-DnsServerForwarder
```

Lists ordinary upstream settings on DNS01. Expect .31 after Day 07. Inspect Conditional Forwarders separately.

```powershell
Clear-DnsServerCache
```

Confirm only on the isolated practice resolver. Drops cached responses for all its users. Expect fresh upstream queries afterward, not deletion of zones.

```powershell
Add-DnsServerPrimaryZone -Name office.test -ZoneFile office.test.dns -DynamicUpdate None
```

Creates the named file primary with automatic updates off. Run once instead of the GUI. Verify with Get-DnsServerZone, as no output can be normal.

```powershell
Add-DnsServerResourceRecordA -ZoneName office.test -Name fs01 -IPv4Address 192.168.50.40
```

Writes the short owner in the specified zone. Verify by querying DNS01. Do not repeat an existing creation or assume a PTR was added.

## Directory diagnostics

> Use elevated PowerShell on a lab controller with AD DS tools. Member-side discovery requires nltest on that PC. Use diagnostic commands only within the lab.

```powershell
dcdiag /test:dns /DnsBasic
```

Selects the DNS test and limits it to basic checks. Read individual controller results for service, connectivity and zone issues.

```powershell
dcdiag /test:dns
```

Broader diagnostic on a controller. Some checks can make temporary registrations or attempt external resolution. Review scope first. Offline forwarding failures need context.

```powershell
nltest /dsgetdc:ad.example.com /force
```

Request a fresh controller selection for the named domain. Expect DC01 and flags. Run from the affected member if available to reflect its network view.

```powershell
repadmin /replsummary
```

Summarizes directory replication failures and largest delay across partners. Zero failures do not prove a specific record exists. One controller has no partner to compare.

```powershell
dcdiag /test:dns /DnsRecordRegistration
```

Checks expected controller registrations. Compare reported missing record names with the authoritative zone. Correct registration causes before considering manual edits.
