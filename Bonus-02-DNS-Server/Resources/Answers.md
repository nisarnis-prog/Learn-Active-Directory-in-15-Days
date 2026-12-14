# Daily, assessment and project answers

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

## Daily checks and assessment key

### Daily practice answers

01 · TEST01 asks .30 for the host address. It would contact .40 for files. The example has no running file service.

02 · Up to 210 seconds remain if the entry is retained without a refresh. The authoritative value may already be newer.

03 · Use a secondary for local answers until expiry. A stub cannot replace unreachable authorities. Delegate a child if the branch owns its data.

04 · No. A CNAME cannot share files with an ordinary A record. Mail routing needs an addressable host as the MX target.

05 · Running proves service state. The server still needs a loaded zone and a record for fs01.

06 · Update the host address, remove the obsolete PTR and add the corresponding new PTR. The alias still names fs01.

07 · With both routes going to .31, the default could also find branch.test. Test the narrower rule in isolation and inspect its saved address.

08 · DNS supplies candidates. Locator checks a suitable controller can respond from the querying machine’s perspective.

09 · Offline devices may miss refresh windows. Review leases and rights before concluding an asset is retired.

10 · Timeout means no timely reply. A missing-name response is an explicit result from a server.

### Final assessment answers

| Item | Answer | Item | Answer |
|---|---|---|---|
| 1 | DNS01 · .30 | 2 | 360 seconds |
| 3 | Stub | 4 | Mail preference |
| 5 | FS01 .40, DNS01 .30 | 6 | 40.50.168.192.in-addr.arpa |
| 7 | Cache or default route | 8 | UDP port 389 |
| 9 | Owner or permissions | 10 | No, only TCP reachability |

> A correct label is just the start. For items 7–10 describe one check that would distinguish the likely causes.

## Capstone solution and evidence

### Expected configuration

DNS01 is authoritative for office.test and 50.168.192.in-addr.arpa. Use manual records and no transfers after the optional labs. DNS02 is authoritative for branch.test and partner.test. Both use manual records. TEST01 has no alternate resolver.

1. On DNS01 open DNS Manager > office.test. Verify fs01 A .40 and files CNAME fs01.office.test. Under the reverse zone confirm 40 PTR fs01.office.test. Inspect each zone’s Properties > General and Zone Transfers.

2. On DNS01 inspect Conditional Forwarders > branch.test > Properties for .31. Check server Properties > Forwarders for .31. On DNS02 verify the pc records in each primary. No data should point back to an upstream loop.

3. On TEST01 run each command without a server to test its configured path. Match the results in order.

```powershell
nslookup fs01.office.test
```

```powershell
nslookup files.office.test
```

```powershell
nslookup 192.168.50.40
```

```powershell
nslookup pc.branch.test
```

```powershell
nslookup pc.partner.test
```

| Query | Expected evidence |
|---|---|
| Host and alias | .40 for both, files leads to fs01 |
| Reverse | fs01.office.test |
| Branch and partner | .61 and .62 respectively |

### Example fault report • expected behavior

With unused .99 configured, the default query times out while an explicit request to .30 returns .40. The server data is intact. Restore .30 in TEST01 IPv4 Properties and repeat the five checks. If both paths fail, investigate DNS01 before blaming the adapter.

> Close the project by preserving your notes and restoring temporary test values. Shut down the isolated guests when finished. Do not copy practice zones into the AD environment.
