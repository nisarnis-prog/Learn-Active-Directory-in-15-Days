# Day 10 · DNS Troubleshooting

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## DNS Troubleshooting

> Goal • Separate a bad client setting from bad source data, an unreachable service and a failed upstream lookup.

### Decision tree • start on TEST01

| Question | If yes | If no |
|---|---|---|
| Only one PC fails? | Check its adapter | Check shared DNS |
| Direct query replies? | Read response code | Check path and service |
| Correct host answer? | Compare client cache | Check owner and type |
| Local zone works? | Inspect forwarding | Check zone loaded |
| AD discovery fails? | Test SRV and locator | Check application |

1. Write down the exact name, requested type, time and server. Use the FQDN. On TEST01 run the checks in order. The last bypasses automatic server choice.

```powershell
ipconfig /all
```

```powershell
Resolve-DnsName fs01.office.test -Type A -DnsOnly
```

```powershell
nslookup fs01.office.test 192.168.50.30
```

2. Expect .50 on TEST01, DNS .30 and a .40 answer. If only the normal resolver fails, inspect the adapter and cache. If both fail, on DNS01 open DNS Manager > Forward Lookup Zones > office.test. Confirm the zone is loaded and fs01 is an A record.

3. On DNS01 run Get-Service DNS. For a stopped service, review logs first. If this is an intentional practice stop, open Windows+R > services.msc > DNS Server > Start. Never restart a shared service just to clear a cache.

4. Repeat the exact failed query. Record the before and after answers. Test files.office.test next. If both names work and a file still will not open, investigate the application separately. FS01 has no live file service here.

> Check 10 — Why is a timeout different from a missing name? A reply with NXDOMAIN says the queried name does not exist in that view. SERVFAIL means resolution failed. No response tells you neither.

## Reproduce a client fault safely

> Required • TEST01 only. Save its existing DNS setting. First verify the Day 06 lookup succeeds. Use a local console and change only one setting.

1. Press Windows+R > ncpa.cpl. Open the connected adapter > Properties > Internet Protocol Version 4 > Properties. Record preferred DNS .30. Temporarily change only Preferred DNS server to 192.168.50.99, reserved unused in this lab. OK > Close.

2. Run the two lines in PowerShell. The first should time out. The second should still find .40, showing the record exists. If .99 responds, stop and recheck isolation.

```powershell
nslookup fs01.office.test
```

```powershell
nslookup fs01.office.test 192.168.50.30
```

3. Immediately restore preferred DNS 192.168.50.30 by the same path, even if the result differs. Repeat both lines and confirm the same answer. Inspect ipconfig /all. Do not leave the wrong server configured.

### Compare ordinary DNS with a TCP-only request

```powershell
Test-NetConnection 192.168.50.30 -Port 53
```

```powershell
Resolve-DnsName fs01.office.test -Server 192.168.50.30 -Type A -TcpOnly
```

The first checks whether a TCP connection opens. TcpTestSucceeded does not validate a DNS answer or UDP. The second sends an actual DNS request over TCP. Ordinary small DNS queries commonly use UDP and may retry over TCP. A normal lookup alone does not prove the transport used.

**Direct request fails → Check DNS service → Compare UDP and TCP**

On DNS01 inspect Windows Defender Firewall with Advanced Security > Inbound Rules. Check DNS Server rules for the active profile and both transports on local port 53. Do not disable the firewall. Definitive UDP confirmation needs approved packet or protocol evidence showing the request and reply.

> Use the casebook by symptom. Each case names a test, a likely cause and a check after correction. Any internet case is a paper scenario on these offline networks.
