# Day 02 · How DNS Resolution Works

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## How DNS Resolution Works

> Goal • Trace one lookup and predict why two computers can briefly see different addresses.

A cache is a temporary store. Windows first looks for usable local information, including cached answers and entries from the Hosts file. On a miss the client normally requests a final answer from its resolver. This is a recursive request. A top-level domain (TLD) such as .com is just below the root.

### A public example on paper

Assume empty caches, no forwarder and a simple A record. Each row is a separate exchange. The resolver, not the PC, follows each referral. A referral points to other servers.

| Resolver asks | Question about | Response to resolver |
|---|---|---|
| Root server | www.example.com | Try .com servers |
| .com server | www.example.com | Try example.com servers |
| Zone authority | www.example.com | Host address |

**PC requests → Resolver follows referrals → PC receives answer**

These are iterative queries. A resolver can use a cached delegation to skip a step. DNS01 already holds office.test, so its local host lookup needs no root query. The isolated lab cannot resolve arbitrary internet names.

### Watch a cached answer • after Day 06

1. On TEST01 open Start > Windows PowerShell. Ask through the normal client resolver, then look in its local cache.

```powershell
Resolve-DnsName fs01.office.test -Type A -DnsOnly
```

```powershell
ipconfig /displaydns
```

2. Look for fs01.office.test and Time To Live (TTL), the remaining lifetime in seconds. Repeat the second command after a short pause. An unrefreshed entry should count down. A new query or local policy can change what you see.

3. If absent, check the adapter and the Day 06 direct query. A direct nslookup test alone may bypass the client cache. Negative responses can also be cached, briefly hiding a newly created name.

> Remember • Expiry permits another lookup. It does not delete the source record. Check 02 — A record was cached for 300 seconds 90 seconds ago. How long might the old answer remain?
