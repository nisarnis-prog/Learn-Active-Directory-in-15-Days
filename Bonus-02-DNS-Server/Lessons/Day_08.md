# Day 08 · Active Directory-Integrated DNS

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## Active Directory-Integrated DNS

> Optional AD route • Inspect where records live and how a member finds a controller. Use the existing AD switch only. Independent learners can trace the example on paper.

[Prerequisite · AD Day 06 — Install Active Directory](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=16)

[Prerequisite · AD Day 07 — Understanding DNS](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=19)

### Read the zone without changing it

1. On DC01 open Server Manager > Tools > DNS > DC01 > Forward Lookup Zones. Right-click ad.example.com > Properties > General. Read Type, Replication and Dynamic updates. Cancel after inspection.

**Illustration · Zone Properties · illustrative values**

| Selection | Value |
|---|---|
| Type | Active Directory-Integrated |
| Replication | Read the configured scope |
| Dynamic updates | Secure only |

2. In elevated PowerShell on DC01 inspect the local zone. Expect IsDsIntegrated True. A zone shown as Primary can still be directory backed. If false, check which server and zone you opened. Do not convert it just to match an illustration.

```powershell
Get-DnsServerZone -Name ad.example.com
```

### Who receives a change?

| Scope | Eligible recipients |
|---|---|
| Domain DNS | DNS servers on controllers in this domain |
| Forest DNS | DNS servers on controllers across the forest |
| Legacy domain | All controllers in the domain |
| Custom partition | Controllers enlisted in that partition |

A forest is a group of related AD domains. A partition is a portion of directory data copied to a defined group. Sharing a forest does not automatically give every controller every zone. Read-only controllers cannot accept ordinary local writes.

> A second eligible DNS controller can provide another internal resolver. One controller cannot demonstrate replication between partners. Never use a public alternate as backup for a private AD zone. No settings need to change in this exercise.

## Trace a controller lookup

> CLIENT01 • Use the existing member PC. A directory application needs a suitable controller, not simply the address of the domain itself.

[Prerequisite · AD Day 11 — Join a Computer to the Domain](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=28)

1. Open Start > Windows PowerShell. Run ipconfig /all. The active DNS server should be 192.168.50.10. Keep the existing static .20 or approved lease. If different, check Day 09 before changing anything.

2. Ask for service records. Read the target hostname and port. Then look up the address for that target. These lines assume the original single-controller lab.

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com 192.168.50.10
```

```powershell
nslookup dc01.ad.example.com 192.168.50.10
```

**SRV names DC01 → A gives .10 → LDAP ping · UDP 389**

Expect dc01.ad.example.com and service port 389, then .10. LDAP means Lightweight Directory Access Protocol. Windows can also use IPv6, cached choices and site-specific records. DC Locator uses a connectionless LDAP ping to check candidates. The _tcp label in this SRV name does not describe that UDP probe. Later directory searches can use LDAP over TCP 389.

3. In elevated PowerShell on CLIENT01 if nltest is installed, or on DC01 for a separate server-side check, request rediscovery. The latter checks DC01’s view only.

```powershell
nltest /dsgetdc:ad.example.com /force
```

4. Look for a controller name, address and capability flags. A successful DNS lookup followed by failed discovery points to availability, site or network issues. On DC01 in DNS Manager inspect _msdcs.ad.example.com > dc > _tcp if present as a separate zone, or the matching nested path. Look for _ldap.

```powershell
dcdiag /test:dns /DnsBasic
```

> Run this basic diagnostic elevated on DC01. Inspect individual failures before taking action. Do not invent SRV entries. Check 08 — What extra evidence does controller discovery supply after a DNS reply?
