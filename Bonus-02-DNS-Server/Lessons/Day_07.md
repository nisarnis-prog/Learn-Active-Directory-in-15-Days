# Day 07 · Forwarders and Conditional Forwarders

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## Forwarders and Conditional Forwarders

> Goal • Make two names outside office.test resolve through DNS01. Prove which setting supplies each route, even though the same server hosts both zones.

### Required • prepare DNS02 before touching DNS01

1. Complete Day 05 on DNS02. Open Server Manager > Tools > DNS > DNS02. Right-click Forward Lookup Zones > New Zone. Use the Day 06 primary wizard twice with the following values. Choose new files and Do not allow dynamic updates for both.

| Zone | New file | New Host (A) |
|---|---|---|
| branch.test | branch.test.dns | pc → 192.168.50.61 |
| partner.test | partner.test.dns | pc → 192.168.50.62 |

2. In each zone right-click > New Host (A or AAAA). Enter pc and its address from the table. Leave PTR clear. Select Add Host > OK > Done. These are example records only.

3. From DNS01 ask the upstream server directly. Verify .61 then .62. If either fails, inspect DNS02 first. No forwarding rule can repair missing upstream data.

```powershell
nslookup pc.branch.test 192.168.50.31
```

```powershell
nslookup pc.partner.test 192.168.50.31
```

**TEST01 → DNS01 · resolver → DNS02 · two zones**

### Why use a forwarder?

A forwarder takes queries a resolver cannot answer locally. It can centralize policy or reach a private domain. Root hints are a starting list for independent internet recursion. Neither public roots nor a public resolver can supply these private test records.

4. On DNS01 open DNS Manager > right-click DNS01 > Properties > Advanced. Check that Disable recursion is clear. On Root Hints inspect without editing. Cancel. If recursion is intentionally disabled by policy, stop and use a fresh practice server.

> Record the current Forwarders list and root-hint fallback choice before continuing. Use an empty starting list and no existing branch.test rule on this disposable DNS01.

## Prove which forwarding rule works

> Required • On DNS01 test the narrower rule first. A working default forwarder could otherwise hide a missing conditional rule.

1. In DNS Manager expand DNS01. Right-click Conditional Forwarders > New Conditional Forwarder. Set DNS Domain to branch.test. Click the address field under master servers, type 192.168.50.31, press Enter and wait for validation. Keep the default timeout. Choose OK.

**Illustration · New Conditional Forwarder**

| Selection | Value |
|---|---|
| DNS Domain | branch.test |
| Master server | 192.168.50.31 |
| Test name | pc.branch.test |

2. On TEST01 run both queries below. Expect .61 for branch. Without a default forwarder, partner should fail on this isolated switch. A timeout may take several seconds. If both succeed inspect existing zones, forwarders and cached answers.

```powershell
nslookup pc.branch.test 192.168.50.30
```

```powershell
nslookup pc.partner.test 192.168.50.30
```

3. On DNS01 right-click the server > Properties > Forwarders > Edit. Enter 192.168.50.31 and press Enter. Choose OK. Clear Use root hints if no forwarders are available for this offline exercise if selectable. Apply > OK. Never point DNS02 back to DNS01 for the same unresolved names.

4. In elevated PowerShell on this practice DNS01 only, run the first line below. Expect .31 in the address list. If a failed response is still cached, the second line clears the entire server cache after confirmation. This can increase traffic. Repeat step 2. Now expect .61 and .62.

```powershell
Get-DnsServerForwarder
```

```powershell
Clear-DnsServerCache
```

> Timeouts may permit further attempts within the recursion budget and settings. A normal NXDOMAIN is a negative answer. Do not assume a conditional rule will fall through to the default. Check 07 — Why test branch before adding the default?

Undo in reverse order using Properties > Forwarders > Edit to restore the saved values and checkbox, then delete only your branch.test conditional rule. Retain both for the project.

## Optional lab · restricted secondary

> Goal • Let DNS02 serve a read-only copy of office.test. Finish the forwarding tests first. No transfer to an unrestricted list is needed.

1. On DNS01 open DNS Manager > Forward Lookup Zones > office.test > Properties > Zone Transfers. Note previous settings. Select Allow zone transfers > Only to the following servers > Edit. Add 192.168.50.31, press Enter and confirm the IP. Choose OK > Apply > OK.

2. On DNS02 right-click Forward Lookup Zones > New Zone > Next > Secondary zone > Next. Enter office.test > Next. In Master DNS Servers add 192.168.50.30 and press Enter. Choose Next > Finish. Refresh the zone. Do not add another writable primary.

**Illustration · Secondary zone · DNS02**

| Selection | Value |
|---|---|
| Zone | office.test |
| Source | 192.168.50.30 |
| Transfer allowed to | 192.168.50.31 only |

3. On DNS02 inspect the local zone and its SOA. On DNS01 compare the source serial. Ask for the host directly on the copy.

```powershell
Get-DnsServerZone -Name office.test
```

```powershell
nslookup -type=SOA office.test 192.168.50.30
```

```powershell
nslookup -type=SOA office.test 192.168.50.31
```

```powershell
nslookup fs01.office.test 192.168.50.31
```

Expect Secondary, matching serials after convergence and .40. A successful recursive answer alone would not prove a transfer. If the zone is unloaded, check the master address, permitted receiver and TCP port 53. On DNS02 right-click the secondary > Transfer from Master and refresh. Do not open transfers to all servers to diagnose a failure.

### PowerShell alternative to step 2 on DNS02

```powershell
Add-DnsServerSecondaryZone -Name office.test -ZoneFile office.test.dns -MasterServers 192.168.50.30
```

MasterServers supplies the source. ZoneFile names the local copy. To undo, confirm Secondary on DNS02, delete just that copy and restore the original transfer settings on DNS01. Do this before the stub lab.

## Optional lab · follow a stub

> Goal • Keep location information for a zone without copying every host. Use DNS02 after removing the secondary. Never create two zone types with the same name on one server.

### Prepare a usable name server

1. On DNS01 verify dns01.office.test resolves to .30. In DNS Manager > Forward Lookup Zones > office.test > Properties > Name Servers record the original list. If missing, choose Add, enter dns01.office.test. and Resolve. Verify .30 before OK > Apply. Keep the original entries.

2. For this exercise the master must allow the stub’s authority data refresh. Use the previous page’s restricted transfer setting on DNS01 for .31 only. Never grant a broad transfer permission. Check SOA and NS directly before continuing.

```powershell
nslookup -type=NS office.test 192.168.50.30
```

3. On DNS02 open DNS Manager > Forward Lookup Zones > New Zone > Next. Select Stub zone > Next. Set office.test, choose a new zone file and enter master 192.168.50.30. Press Enter > Next > Finish. Use a fresh filename office-stub.dns if the secondary file remains.

**DNS02 reads stub → NS address · .30 → DNS01 answers for fs01**

4. Refresh the stub. Look for SOA, NS and required address data, not a full list of office hosts. In elevated PowerShell on DNS02 run the checks below. Expect Stub, then .40 with DNS01 reachable and recursion enabled. A cached .40 alone proves nothing about the stub.

```powershell
Get-DnsServerZone -Name office.test
```

```powershell
nslookup fs01.office.test 192.168.50.31
```

If it fails, confirm that the NS hostname has an address and the master is reachable. A conditional forwarder uses configured IPs. A stub learns authoritative names as the zone changes. Delegation instead belongs in a parent zone and gives a child authority.

> Undo • Verify Stub on DNS02 before deleting the stub. Restore the transfer policy and remove only the NS entry you added. Preserve DNS01’s primary and both DNS02 practice zones.
