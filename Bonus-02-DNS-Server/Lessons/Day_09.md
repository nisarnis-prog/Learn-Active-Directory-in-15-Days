# Day 09 · DNS Security and Maintenance

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## DNS Security and Maintenance

> Goal • Identify who can change a record, when it might become stale and which evidence to collect before cleanup.

### Optional AD lab • secure updates

Dynamic updates let computers or an authorized service request changes automatically. On DC01 use DNS Manager > Forward Lookup Zones > ad.example.com > Properties > General. Record the original setting. Secure only requires an AD-integrated zone. Authentication identifies the requester. Permissions still determine whether the change succeeds.

1. If Secure only is selected, leave it. For a configuration drill use a temporary zone on the isolated DC01 instead of changing the existing domain.

2. Right-click Forward Lookup Zones > New Zone > Next > Primary zone. Select Store the zone in Active Directory. Choose replication to DNS servers on controllers in this domain. Name the zone update-drill.test. Select Allow only secure dynamic updates > Next > Finish.

3. Reopen the drill zone’s General tab. To configure an existing drill zone, select Secure only in Dynamic updates > Apply > OK. Check the result from elevated PowerShell on DC01.

```powershell
Get-DnsServerZone -Name update-drill.test | Select-Object ZoneName,IsDsIntegrated,DynamicUpdate
```

The pipe sends zone data to Select-Object to show three fields. Expect True and Secure. This confirms policy, not a successful write. If unavailable, recheck zone storage. Never weaken permissions or enable insecure updates to bypass an error.

4. In DNS Manager select View > Advanced. Open an existing AD record’s Properties > Security > Advanced if available. Read the owner and access list, then Cancel. An account that created a record may be the only ordinary writer. Do not replace ownership as a shortcut.

> Cleanup • Confirm the drill zone contains only the initial records. Delete only update-drill.test from DC01 and verify it disappears. AD zone deletion replicates. Keep file-based practice zones set to no dynamic updates.

## Connect a lease to its DNS records

> Optional DHCP route • Use DC01 and CLIENT01 only if the existing DHCP lab is active. A lease gives an address for a period. Its DNS records have separate lifetimes.

[DHCP Chapter 08 · DHCP options and DNS integration](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=8)

[DHCP Chapter 09 · Configure and test Windows clients](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=9)

[DHCP Chapter 10 · reservations, exclusions and lease management](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=10)

1. On CLIENT01 open PowerShell > ipconfig /all. Note the actual IPv4 lease, DHCP server, DNS servers and connection-specific suffix. Compare with the table. A manual adapter override can supersede the DNS setting.

| Option | Expected here | Meaning |
|---|---|---|
| 006 | 192.168.50.10 | Where to send DNS questions |
| 015 | ad.example.com | Connection DNS suffix |
| 003 | Unset | No router on this switch |

2. On DC01 open Server Manager > Tools > DHCP > DC01 > IPv4 > AD-LAB-SCOPE > Scope Options. Inspect 006 and 015. Right-click the scope > Properties > DNS. Read whether updates depend on the client request or the server always updates both records. Cancel without changes.

3. In DNS Manager find the CLIENT01 A record. Compare the lease with the answer below. For a reverse check substitute the actual leased address for .20 in the second command. A PTR requires a matching reverse zone.

```powershell
nslookup client01.ad.example.com 192.168.50.10
```

```powershell
nslookup 192.168.50.20 192.168.50.10
```

The client may register its own A while DHCP handles PTR, or DHCP may handle both. Compare record owner with the expected writer. A new lease alone cannot overwrite another identity’s protected entry. Check update errors before assigning blame to caching.

> Do not force client registration over a DHCP-owned record. Review the intended updater and its delegated rights. With a static CLIENT01, skip the lease steps and compare the approved .20 address directly.

## Decide whether a record is stale

> Inspect only • Use DC01 and an AD zone. Aging tracks timestamps. Scavenging is the separate operation that removes eligible records.

1. Open DNS Manager > View > Advanced. Right-click ad.example.com > Properties > General > Aging. Read Scavenge stale resource records, No-refresh interval and Refresh interval. Cancel twice.

2. Right-click DC01 > Properties > Advanced. Read Enable automatic scavenging of stale records and its period. Cancel. A zone setting alone does not schedule cleanup. Never choose Scavenge Stale Resource Records during this inspection.

3. Select the zone and inspect timestamps in the record list or host Properties. Compare the values below with the console. Run the commands as a DNS administrator on DC01.

```powershell
Get-DnsServerZoneAging -Name ad.example.com
```

```powershell
Get-DnsServerScavenging
```

**Last timestamp → No-refresh interval → Refresh interval → Eligible later**

### Work a timeline on paper

Suppose a timestamp is Monday at noon and each interval is seven days. A routine refresh normally cannot move the timestamp during week one. A real address change can still update data. During week two a successful refresh restarts the clock. Without one, eligibility begins after the two intervals, subject to other safeguards and the next scan.

Static records with timestamp zero normally do not age. TTL controls cached answers only. Check offline laptops, DHCP lease duration, renewal patterns, failed updates, record ownership and replication health before judging a timestamp.

[DHCP Chapter 11 · Lease renewal, rebinding, T1 and T2](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=11)

> Check 09 — Why could deleting an old-looking record break a working laptop? Before any real cleanup, preserve backups, review candidate records with their owners and plan restoration. Turning off a schedule cannot recover deleted records.

## Monitor, document and recover

> Practice • DNS01. Capture evidence before a change. Use a new export filename each time and keep it inside the lab.

1. Open Server Manager > Tools > Event Viewer. Expand Applications and Services Logs > DNS Server. Select Filter Current Log > Last 24 hours > Critical, Error and Warning > OK. Open an event and record time, ID, server and message. Clear the filter to include informational events. An empty view alone does not prove health.

2. In elevated PowerShell record the following in your lab notes. Include the adapter, forwarders, conditional rules, zone type, transfer restrictions, prior values and who made each change.

```powershell
Get-DnsServerZone
```

```powershell
Get-DnsServerForwarder
```

```powershell
Get-DnsServerResourceRecord -ZoneName office.test
```

```powershell
Export-DnsServerZone -Name office.test -FileName office-review-01.dns
```

3. In File Explorer open %SystemRoot%\System32\dns and inspect the named export read-only. Check for fs01 and its address. If the name exists, use a new suffix. Protect the file because it reveals private names. An export is a record reference, not a complete backup of permissions, AD or server configuration.

### Recovery rehearsal • single record

In DNS Manager > office.test > New Host add restore-demo at 192.168.50.71, no PTR. Save its values. Delete only this disposable record, recreate it from your note and run the lookup below. Expect .71. Remove the test entry again. For a lost zone, recover from a verified backup in isolation and compare records before cutover. AD recovery requires a supported directory/system-state recovery plan.

```powershell
nslookup restore-demo.office.test 192.168.50.30
```

### What DNSSEC protects

Cache poisoning introduces false answers. DNSSEC validators check digital signatures against trusted keys through a chain of trust. A signed zone needs key management and a trust path. This does not encrypt queries, replace access controls or guarantee that a service is safe. No signing change is needed here.
