# Troubleshooting · 24 worked cases

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

## Troubleshooting cases 1–4

### 1 · Internet by IP only

On a connected network, reaching an IP but failing by name suggests resolver or upstream trouble. In the offline lab public failure is expected.

```powershell
ipconfig /all
```

Compare the listed DNS server with policy and check an internal control name. Restore the intended resolver. In a connected environment verify the approved public name returns an address. Never attach this lab to test it.

### 2 · Internal site fails

A stale alias or missing host can break one site even though others work. Use files as the lab stand-in.

```powershell
nslookup files.office.test 192.168.50.30
```

Compare with fs01 directly. Correct the alias target using Day 06 and verify .40. If the answer is correct, check the application separately.

### 3 · Only TEST01 fails

A stale manual DNS override can send requests to the wrong network.

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

Match the active interface with ipconfig /all. Restore .30 under IPv4 Properties. Verify nslookup fs01.office.test works without a server argument.

### 4 · Short names fail

A missing suffix can leave fs01 ambiguous. The standalone PC need not have a suffix.

```powershell
nslookup fs01.office.test.
```

Compare the short query. Use the full name in this workgroup. On DHCP clients check option 015. Verify the intended FQDN returns .40 in the practice lab.

## Troubleshooting cases 5–8

### 5 · Old answer on one PC

The server is current but a local positive or negative entry persists.

```powershell
ipconfig /displaydns
```

Compare TTL with a direct nslookup. Wait for expiry or use elevated ipconfig /flushdns on the affected lab PC. Repeat the normal lookup and compare.

### 6 · NXDOMAIN after creation

The wrong zone, a typo or a cached negative reply may hide a new record.

```powershell
nslookup fs01.office.test. 192.168.50.30
```

Check office.test for the exact owner. Correct the entry or wait for negative cache expiry. Verify the authoritative answer and then the client path.

### 7 · SERVFAIL from DNS01

The resolver replied but could not finish, perhaps because its upstream is unreachable or validation failed.

```powershell
nslookup pc.partner.test 192.168.50.31
```

Compare the same query at .30. Check server events and the .31 forwarding path. Repair the upstream or trust issue without disabling validation. Retest for .62 via .30.

### 8 · No response from DNS01

A wrong address or disconnected switch can drop a request before DNS processes it.

```powershell
nslookup dns01.office.test 192.168.50.30
```

Compare both adapters with the topology and confirm the service is running. Restore private switch membership. Repeat and expect .30.

## Troubleshooting cases 9–12

### 9 · DNS service unavailable

All local names time out and the server may have failed to start.

```powershell
Get-Service -Name DNS
```

On DNS01 inspect DNS Server events. Resolve the logged cause, then start the service in services.msc if authorized. Confirm Running and a direct .40 answer.

### 10 · TCP works, ordinary queries fail

A UDP path problem is possible. Small queries commonly use UDP.

```powershell
Resolve-DnsName fs01.office.test -Type A -Server 192.168.50.30 -TcpOnly
```

Compare with the normal query. Check UDP 53 policy and approved trace evidence. Restore the intended scoped rule if missing. Verify a UDP reply as well as the .40 answer.

### 11 · Small answers work, transfers fail

A blocked TCP path can prevent large replies or transfers despite successful small queries.

```powershell
Test-NetConnection 192.168.50.30 -Port 53
```

Run from DNS02. Inspect TCP 53 rules on DNS01. Restore approved access and verify TcpTestSucceeded plus a successful secondary refresh.

### 12 · Address points to the wrong host

A manually created PTR may still reference a retired name.

```powershell
nslookup 192.168.50.40 192.168.50.30
```

Check owner 40 under 50.168.192.in-addr.arpa. Correct its target and confirm fs01.office.test resolves back to .40.

## Troubleshooting cases 13–16

### 13 · Intermittent wrong destination

Several A records can be deliberate balancing or an accidental old address.

```powershell
Resolve-DnsName fs01.office.test -Type A -Server 192.168.50.30
```

Compare all addresses with inventory. Preserve intentional targets. Remove only a confirmed obsolete entry and verify the full set after TTL expiry.

### 14 · Stale source record

Every resolver returns the same retired address. A registration may have failed.

```powershell
Get-DnsServerResourceRecord -ZoneName office.test -Name fs01
```

On DNS01 compare the owner and data with the plan. Correct the manual address to .40. Recheck direct and cached answers. Do not enable scavenging to fix one record.

### 15 · Default forwarder fails

Local names work but partner.test fails through .30.

```powershell
Get-DnsServerForwarder
```

Check DNS01 for .31 and query pc.partner.test there directly. Restore the default forwarder in Properties. Verify .62 from TEST01 through .30.

### 16 · Conditional rule points elsewhere

branch.test fails after a master address change while local office records work.

```powershell
nslookup pc.branch.test 192.168.50.31
```

Verify .61 at source. Inspect DNS01 > Conditional Forwarders > branch.test > Properties. Restore .31 and retest via .30. Compare the rule itself because a default can mask mistakes.

## Troubleshooting cases 17–20

### 17 · Secondary stops updating

A transfer restriction or incorrect master can leave a copy behind.

```powershell
nslookup -type=SOA office.test 192.168.50.31
```

Compare .30 serial and local zone type. In the secondary lab permit .31 only and check TCP. Transfer from Master, then confirm equal serials and .40.

### 18 · Name exists but no IPv6 answer

A successful response with no requested data differs from NXDOMAIN. FS01 has only an A record.

```powershell
nslookup -type=AAAA fs01.office.test 192.168.50.30
```

Check the A record. Use v6demo.office.test for the AAAA exercise. Verify 2001:db8::40. Never assign a fictional IPv6 address to a real host.

### 19 · Domain join cannot find AD

CLIENT01 may use an external resolver or the wrong suffix.

```powershell
nltest /dsgetdc:ad.example.com /force
```

Check ipconfig /all and the Day 08 SRV lookup. Restore internal .10 through the right adapter or DHCP option. Verify DC01 discovery before returning to AD Day 11.

### 20 · Controller SRV missing

A registration issue or wrong _msdcs zone can prevent discovery.

```powershell
dcdiag /test:dns /DnsRecordRegistration
```

On DC01 inspect Netlogon service and DNS logs. Correct the internal resolver or secure registration problem. Allow Netlogon to refresh, then verify the exact Day 08 SRV target and locator result.

## Troubleshooting cases 21–24

### 21 · Two controllers disagree

In a multi-controller example, a scope mismatch or failed replication can cause different data.

```powershell
repadmin /replsummary
```

Confirm both servers host the same AD partition. Review replication failures and resolve reported connectivity issues first. Compare direct answers after convergence. A single DC cannot demonstrate this case.

### 22 · Lease changes but DNS does not

A protected record may belong to a prior client or updater identity.

```powershell
ipconfig /all
```

Compare CLIENT01’s lease with its direct answer at .10. Review DHCP DNS policy and record permissions on DC01. Restore the designated updater’s rights through approved administration. Verify A and PTR after renewal.

### 23 · Alias fails while the host works

A target entered as a relative name may acquire the zone suffix twice.

```powershell
nslookup -type=CNAME files.office.test 192.168.50.30
```

Inspect the returned name and correct it to fs01.office.test. with the final dot. Repeat an A lookup for files and verify .40.

### 24 · Stub cannot locate an authority

The stub may know an NS name without a usable address.

```powershell
nslookup -type=NS office.test 192.168.50.30
```

Verify the DNS01 name resolves to .30. Correct the address record or master and refresh the DNS02 stub. Verify its NS and glue data, then resolve fs01 via .31.
