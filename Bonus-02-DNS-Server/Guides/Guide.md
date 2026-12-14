# Learn DNS Server from Scratch in 10 Days — Complete Beginner's Guide

Windows Server 2025 — Practical DNS Administration

Daily Tech Learning · Active Directory Bonus 02 · Prepared by Nisar Muhammad   ·   @nisarmohammed

## Contents

- [Start · Before You Begin and lab topology](#section-start)
- [Day 01 · What Is DNS?](#section-01)
- [Day 02 · How DNS Resolution Works](#section-02)
- [Day 03 · Understanding DNS Zones](#section-03)
- [Day 04 · Understanding DNS Records](#section-04)
- [Day 05 · Installing DNS Server on Windows Server 2025](#section-05)
- [Day 06 · Forward and Reverse Lookup Zones](#section-06)
- [Day 07 · Forwarders and Conditional Forwarders](#section-07)
- [Day 08 · Active Directory-Integrated DNS](#section-08)
- [Day 09 · DNS Security and Maintenance](#section-09)
- [Day 10 · DNS Troubleshooting](#section-10)
- [Cases · Troubleshooting · 24 worked cases](#section-cases)
- [Commands · Command reference](#section-commands)
- [Interview · Interview practice · 50 questions](#section-interview)
- [Project · Capstone · open a branch office](#section-project)
- [Checks · Checklists and final assessment](#section-checks)
- [Answers · Daily, assessment and project answers](#section-answers)
- [Glossary · Terms you will see in DNS Manager](#section-glossary)
- [Read · Sources and educational use](#section-read)

<a id="section-start"></a>

**Start**

## Before You Begin

> Choose a route. You can learn DNS without joining a domain or running a DHCP server.

### Starting independently

Read Days 01–04 with no machines running. For Days 05–07 and 10, start with two installed Windows Server 2025 Desktop Experience guests and one Windows 11 Pro guest. Use local administrator accounts. A practical allocation per guest is 2 virtual CPUs, 4 GB RAM and 80 GB disk. For Windows 11 use a supported processor, Secure Boot and virtual TPM 2.0. Allow extra memory and storage for the host. One server suffices through the basic Day 06 labs. A virtual machine (VM) is a computer running inside another computer.

[AD Day 04 · Build Your Own AD Lab · p. 10](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=10)

[AD Day 05 · Install Windows Server · p. 13](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=13)

Use those lessons only for missing prerequisites. Substitute the practice names on the next page. Stop before promotion. Day 08 and the directory inspections in Day 09 are optional on this route.

### Returning with the domain lab

Keep the original machines intact. Use separate guests for the practice network. For Day 08 you need the existing controller and a member PC. These links cover the prerequisites once.

[AD Day 06 · Install Active Directory · p. 16](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=16)

[AD Day 07 · Understanding DNS · p. 19](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=19)

[AD Day 11 · Join a Computer to the Domain · p. 28](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=28)

### If CLIENT01 receives an automatic address

[DHCP Chapter 08 · DHCP options and DNS integration · p. 8](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=8)

[DHCP Chapter 09 · Configure and test Windows clients · p. 9](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=9)

Keep its lease. Skip DHCP setup entirely for the standalone route.

> Read the diagram, predict the result, then run one method. Check before continuing. Results are expectations for isolated labs, never captured runs. Select Contents on any page to return.

## Two networks, one address plan

> A switch connects guests. A private switch has no external adapter. Reusing a subnet is safe here only because no packet can cross between the two switches.

**DNS-PRIVATE · DNS01 · .30 · TEST01 · .50 · DNS02 · .31**

**Existing AD lab · DC01 · .10 · CLIENT01 · .20 or lease**

These are separate switch membership diagrams. No router joins them. Every address below starts with 192.168.50. All machines use mask 255.255.255.0 (/24), a blank default gateway and no alternate DNS. The gateway would send traffic outside the subnet.

| Machine | System | IPv4 ending | DNS ending |
|---|---|---|---|
| DNS01 | Server 2025 | .30 | .30 |
| DNS02 | Server 2025 | .31 | .31 |
| TEST01 | Windows 11 Pro | .50 | .30 |
| DC01 | Server 2025 | .10 | .10 |
| CLIENT01 | Windows 11 Pro | .20 or lease | .10 |

### Check isolation before powering on

1. In Hyper-V Manager select the host > Virtual Switch Manager > New virtual network switch > Private > Create Virtual Switch. Name it DNS-PRIVATE and select OK. Reuse it if already present.

2. For each powered-off practice guest open Settings > Network Adapter > Virtual switch > DNS-PRIVATE > Apply > OK. Check for a single adapter. Keep the existing AD switch separate. Never bridge, route or enable internet sharing between them.

3. Practice guests stay in a workgroup. DNS01 hosts office.test and DNS02 hosts branch.test and partner.test. FS01 (.40) is a reserved example record only. No VM, file share or web service is implied.

> Only DC01 and CLIENT01 belong to ad.example.com. If switches overlap, a client can reach the wrong DNS or DHCP service. Disconnect and correct the switch before testing.

[Networking guide · review IPv4 addressing and subnet masks](https://github.com/nisarnis-prog/Learn-Networking-from-Scratch-in-15-Days)

[Contents](#contents)

<a id="section-01"></a>

**Day 01**

## What Is DNS?

> Goal • Tell a name from an address and identify which computer answers a lookup.

You remember files.office.test. The network delivers packets using addresses. The Domain Name System (DNS) stores typed facts called records, so a computer can ask for the address behind a name. Changing one record can move a service without changing its familiar name.

**TEST01 asks → DNS01 reads office.test → FS01 address · .40**

The arrow shows information flow. DNS01 returns the address to TEST01. TEST01 would then contact the destination directly. In this lab FS01 exists only on paper.

### Read a name from right to left

In fs01.office.test, test is the top-level domain, office is beneath it and fs01 identifies the host. The full name is a fully qualified domain name (FQDN). A final dot marks the DNS root. In a short name such as fs01, Windows may append a configured suffix.

### Who knows the answer?

An Internet Protocol (IP) address identifies a network interface. The client is the requester. A resolver finds an answer. An authoritative server holds the official data for a zone. One server can do both jobs. Internal DNS can hold private names that public resolvers cannot answer. A public website may use a different address inside a company.

Active Directory (AD), Microsoft’s directory for identities and computers, uses service records to locate a domain controller, the server that provides domain services. The controller can also run DNS. These are still separate roles.

### Try it • read only

On any prepared lab PC, open Start > Windows PowerShell. Type the line below and press Enter. Commands in this guide use Windows PowerShell unless otherwise stated.

```powershell
ipconfig /all
```

Find the connected adapter and compare IPv4 Address with DNS Servers. The first belongs to the PC. The second identifies where it sends questions. A blank entry before Day 05 is a setup task, not proof of server failure.

> Remember • Resolving a name does not open a file. Check 01 — Which address should TEST01 ask, and which address would it use to reach FS01?

[Contents](#contents)

<a id="section-02"></a>

**Day 02**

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

[Contents](#contents)

<a id="section-03"></a>

**Day 03**

## Understanding DNS Zones

> Goal • Choose where to edit records, where to keep a copy and when to delegate responsibility.

A domain is a branch of the naming tree. A zone is the part one set of servers manages. A parent can hand a child branch to other servers. Its own zone then stops at that boundary.

**office.test → NS referral for west → west.office.test**

The parent lists the child’s name servers (NS). If a listed server is inside the delegated child, the parent also supplies its address as glue so the resolver can reach it without a circular lookup.

### Choose the data you need

| Type | What it holds | Where to change it |
|---|---|---|
| File primary | Writable source | On its primary server |
| Secondary | Full read-only copy | Edit the source |
| Stub | SOA, NS and glue | Edit the source NS set |
| AD integrated | Directory-backed data | Eligible writable replicas |

A secondary can answer authoritatively even while its source is temporarily unavailable. It stops serving expired data. A stub only helps locate the authorities. An AD-integrated primary uses directory replication, so multiple writable controllers can accept authorized changes.

### How changes travel

The start of authority (SOA) record includes a serial number. A secondary checks it to detect changes. A zone transfer copies the whole zone (AXFR) or differences when supported (IXFR). Restrict recipients because the copy can reveal internal names. A notification prompts a check, not a guaranteed update.

### Practice • choose a boundary

Sketch a head office that keeps editing rights and a branch that needs local answers during a short outage. Compare this with a branch that owns its own child names. Mark the writable server on each sketch. Do not delegate branch.test from office.test. They are siblings.

> Remember • Forward zones answer questions about names. Reverse zones store pointers under address-based names. Check 03 — Which copy can answer locally during an outage? When would a stub be inadequate?

[Contents](#contents)

<a id="section-04"></a>

**Day 04**

## Understanding DNS Records

> Goal • Read the name, lifetime, class, type and data of a record before creating it.

```text
fs01.office.test.  300  IN  A  192.168.50.40
```

Read from left to right. The owner is the name being described. Cache this example for up to 300 seconds. IN is the Internet class. A asks for an IPv4 address. The last field is the answer. Windows forms usually supply the class and a default TTL.

**files.office.test → CNAME → fs01.office.test → A → 192.168.50.40**

### Record reference • examples relative to office.test

| Type | Owner | Data or purpose |
|---|---|---|
| A | fs01 | 192.168.50.40 |
| AAAA | v6demo | 2001:db8::40 (IPv6) |
| CNAME | files | fs01.office.test. |
| PTR | 40 in reverse zone | fs01.office.test. |
| MX | Zone root | 10 mail.office.test. |
| TXT | notice | training-only |
| SRV | _demo._tcp | 0 10 8443 fs01.office.test. |
| NS | Zone root | Authoritative server name |
| SOA | Zone root | Primary, contact, serial, timers |

MX selects a mail exchanger. Lower preference wins. TXT carries text. For a service (SRV), read priority, weight, port and target. Prefer lower priority. Weight influences selection among equal priorities. The service and transport form the first two labels.

### Practice • follow the alias

Read files, follow its canonical name and ask for the host address. A CNAME cannot coexist with ordinary data at that owner, so do not put one at the zone root with its mandatory NS and SOA. Use real host names as MX and SRV targets. A PTR is a separate reverse entry.

> Remember • A record describes data, not a running service. Check 04 — Can files also have its own A record? Why should the MX point to mail instead of a CNAME?

[Contents](#contents)

<a id="section-05"></a>

**Day 05**

## Installing DNS Server on Windows Server 2025

> Goal • Prepare stable addresses, install the role and distinguish a listening server from one that knows your zone.

### Required • set the practice adapters

Begin with the isolated guests from the topology page. Confirm their computer names with hostname in PowerShell. Use the VM console so changing an address cannot disconnect your session. Record the original automatic or manual settings first.

1. On DNS01 press Windows+R, type ncpa.cpl and press Enter. Right-click the connected practice adapter > Properties. Select Internet Protocol Version 4 (TCP/IPv4) > Properties.

2. Select Use the following IP address. Enter the DNS01 row below. Select Use the following DNS server addresses. Enter Preferred DNS server. Leave gateway and alternate DNS blank. Select OK > Close.

**Illustration · IPv4 Properties · DNS01**

| Selection | Value |
|---|---|
| IP address | 192.168.50.30 |
| Subnet mask | 255.255.255.0 |
| Preferred DNS server | 192.168.50.30 |

3. Repeat on the other two guests with their own rows. Leave IPv6 enabled. Do not borrow DC01’s address. Each DNS server will resolve locally after installation.

| Guest | IPv4 address | Preferred DNS |
|---|---|---|
| DNS01 | 192.168.50.30 | 192.168.50.30 |
| DNS02 | 192.168.50.31 | 192.168.50.31 |
| TEST01 | 192.168.50.50 | 192.168.50.30 |

```powershell
ipconfig /all
```

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

Check the active adapter. The second command filters DNS server lists to IPv4. A 169.254 address usually indicates automatic addressing without a lease. Reopen the correct adapter. Name queries may fail before the role exists.

> Undo • Restore the values you recorded, including both automatic options if originally selected. Never apply these rows to CLIENT01.

## Install the role and open DNS Manager

> Required • DNS01 now, DNS02 before Day 07. Start with the static server from the previous page. Use an administrator account. Do not reinstall DNS on DC01.

1. Open Start > Server Manager > Manage > Add Roles and Features. On Before You Begin choose Next. Choose Role-based or feature-based installation > Next.

2. Select a server from the server pool. Highlight the local name and verify its IP. Select Next. On Server Roles tick DNS Server. Keep Include management tools selected and click Add Features.

**Illustration · Add Roles and Features Wizard**

| Selection | Value |
|---|---|
| Destination server | DNS01 · 192.168.50.30 |
| Server Roles | DNS Server selected |
| Features | Keep required tools |

3. Select Next through Features and the DNS Server information page. Review Confirmation > Install. Wait for success, then Close. If warned about dynamic addressing, stop and verify the active adapter first.

### PowerShell alternative • choose one method

Open Start, search Windows PowerShell, right-click > Run as administrator > Yes. Type each command on one line. The first installs the DNS role and console. Skip it after GUI installation. The last two checks apply to either route.

```powershell
Install-WindowsFeature -Name DNS -IncludeManagementTools
```

```powershell
Get-WindowsFeature -Name DNS
```

```powershell
Get-Service -Name DNS
```

Expect Installed and Running respectively. A role can be installed while its service is stopped. Inspect Event Viewer on Day 09 if startup fails.

4. Open Server Manager > Tools > DNS or Windows+R > dnsmgmt.msc. Expand DNS01. Forward Lookup Zones holds names, Reverse Lookup Zones holds pointers and Conditional Forwarders holds routing rules. Select a folder to see its contents on the right.

> Check 05 — Why might the service run but fs01 still fail? Keep the role for Day 06. To undo on a disposable guest after preserving data, use Manage > Remove Roles and Features, select that server, clear DNS Server and confirm removal.

[Contents](#contents)

<a id="section-06"></a>

**Day 06**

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

[Contents](#contents)

<a id="section-07"></a>

**Day 07**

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

[Contents](#contents)

<a id="section-08"></a>

**Day 08**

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

[Contents](#contents)

<a id="section-09"></a>

**Day 09**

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

[Contents](#contents)

<a id="section-10"></a>

**Day 10**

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

[Contents](#contents)

<a id="section-cases"></a>

**Cases**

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

[Contents](#contents)

<a id="section-commands"></a>

**Commands**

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

[Contents](#contents)

<a id="section-interview"></a>

**Interview**

## Beginner questions · 01–06

### 1 · What problem does DNS solve?

It lets a name stay stable when a server moves. Updating the address record changes future answers once cached data expires.

### 2 · Can a DNS server be a client?

Yes. When DNS01 asks DNS02 for another zone it acts as a client of that upstream server while serving TEST01.

### 3 · What is a fully qualified name?

It specifies the complete path to the DNS root. A final dot makes that explicit and prevents suffix expansion.

### 4 · What makes an answer authoritative?

It comes from a server responsible for the zone. A caching resolver may return the same value without holding the zone.

### 5 · What is the difference between a domain and a zone?

A domain includes its descendants. A zone excludes the parts handed to delegated child authorities.

### 6 · Why have A and AAAA records?

They carry IPv4 and IPv6 addresses respectively. A dual-stack host can publish both under one name.

## Beginner questions · 07–12

### 7 · Why use an alias?

A stable service name can follow a changing host. The target still needs address records, and the extra lookup can affect caching.

### 8 · Why create a reverse zone?

It provides a separately administered mapping from an address to a name. Forward data does not automatically guarantee reverse data.

### 9 · Does a PTR prove identity?

No. The reverse zone operator controls that text. Even matching forward and reverse answers do not authenticate a user.

### 10 · What does a mail exchanger preference mean?

A sender normally tries smaller numbers first. The target is a host name with address data, not an IP literal.

### 11 · What can a TXT record prove?

A verifier can ask for a unique token as evidence of DNS control. The published text is readable and should contain no secrets.

### 12 · Why list name servers?

NS records identify authorities. A delegation uses them to tell a resolver where to ask next.

## Beginner questions · 13–17

### 13 · What is the SOA serial for?

It versions the zone so a secondary can detect changes. Compare it on source and copy after an update.

### 14 · What does TTL measure?

It limits reuse of a cached answer in seconds. It does not schedule replication or delete the original.

### 15 · Is a DNS suffix a server?

No. It helps complete short names. A separate resolver address tells the client where to send the resulting question.

### 16 · Can an offline lab teach recursion?

Yes. DNS01 can ask DNS02 for a private answer. Internet root traversal remains a paper example.

### 17 · Why does DNS need both UDP and TCP?

Small questions often use UDP. TCP supports retries after truncation and full zone transfers. Both paths should be considered.

> Try it aloud • Explain why a DNS query can work on a private switch while access to a public site fails. Include the client, the local zone and the absence of a gateway.

## Intermediate questions · 18–25

### 18 · How does a referral differ from recursion?

A referral gives the next authority to contact. A recursive resolver follows those leads on behalf of its client.

### 19 · What can a negative cache contain?

A resolver can retain evidence that a name or requested record is absent. Newly added data may remain invisible until expiry.

### 20 · Why avoid a CNAME at the zone apex?

The apex already needs SOA and NS records. A conventional CNAME cannot coexist there with those ordinary data types.

### 21 · Why is glue needed?

If the child hosts its own name server, finding that server’s address may require reaching the child first. Parent-supplied addresses break the loop.

### 22 · What does a secondary do after refresh fails?

It retries using SOA timing. It can serve the last good copy only until expiry, so availability is time limited.

### 23 · How do AXFR and IXFR differ?

AXFR sends a full zone. IXFR can send changes from a known version if history supports it, otherwise a full copy may be required.

### 24 · Why choose a stub over a secondary?

A stub tracks authority information without holding the whole data set. It needs reachable authorities to answer ordinary host questions.

### 25 · When is conditional forwarding useful?

It directs a specific suffix to known resolvers, such as a partner’s private namespace, while retaining a different default route for other names.

## Intermediate questions · 26–34

### 26 · What happens when recursion is disabled?

The server can still answer for its own zones. It will not perform recursive work for clients, including normal forwarding.

### 27 · How do SRV priority and weight interact?

Clients prefer the lowest eligible priority. Weight distributes selection within that group rather than overriding priority.

### 28 · Why does AD use DNS partitions?

Partitions limit who receives records. A domain-specific zone need not replicate to every DNS controller in a forest.

### 29 · Does secure update mean any domain user can edit a record?

No. The updater must authenticate and have permission for the specific change. Existing ownership often explains failed replacements.

### 30 · How does an LDAP ping differ from an LDAP search?

Locator checks candidate availability via UDP 389. A later application can open TCP 389 for directory operations.

### 31 · Why avoid public DNS on a domain member?

A public resolver normally cannot see private locator records. Its negative reply can stop a lookup instead of triggering another server.

### 32 · What is the no-refresh interval for?

It suppresses repetitive timestamp updates to reduce replication work. A genuine data change can still update the record.

### 33 · How does signing differ from secure updates?

Signing lets validators check answer integrity. Secure updates control writes to the zone. Neither encrypts all traffic.

### 34 · Why limit transfers even for a private network?

A complete copy reveals many hosts at once. Permit only designated replicas and review who can reach the transfer service.

## Scenario questions · 35–42

### 35 · A move is planned tomorrow. When do you lower TTL?

Lower it before cutover and allow the previous TTL to pass first. Existing caches do not retroactively adopt the shorter value.

### 36 · One user sees an old address. What comes first?

Compare their normal lookup with the correct authority. Check local cache and Hosts entries before changing a shared record.

### 37 · The website fails but its name resolves. What next?

Verify the returned address against inventory, then check application connectivity and certificates. DNS success does not establish service health.

### 38 · Why might a valid name return no MX data?

The owner may exist with other types only. Check the mail domain itself rather than its mail host and distinguish an empty response from NXDOMAIN.

### 39 · Why could only the first branch lookup be slow?

A resolver might need upstream work before caching. Compare a cold and warm query and inspect upstream timeouts before changing TTL.

### 40 · A conditional rule was deleted but queries still work. Why?

A cached result or a default resolver with the same data can hide the loss. Inspect configuration and retest with uncached data.

### 41 · The first DNS server returns NXDOMAIN. Should a second always be tried?

No. A negative response is meaningful. Check the first server’s namespace and replication instead of assuming failover.

### 42 · A user changed departments and gets a wrong short name. Why?

A different search suffix can select another zone. Test both complete names and inspect the adapter suffix and policy.

## Scenario questions · 43–50

### 43 · A laptop was offline for a month. Delete its record?

Check lease history, ownership, last registration and asset status first. An old timestamp alone does not authorize deletion.

### 44 · A new DHCP identity cannot update old names. Why?

Prior permissions may still protect those records. Identify the intended updater and repair narrow rights instead of allowing anonymous writes.

### 45 · A branch can resolve old names but no new ones. What evidence helps?

Check the secondary’s serial, last refresh and master reachability. A cached answer or unexpired old zone can mask a broken transfer.

### 46 · An admin proposes a second primary for resilience. What is the risk?

Independent writable files can diverge. Use a restricted secondary or an appropriate AD-integrated replica for coordinated data.

### 47 · The controller’s A record works but sign-in fails. What else matters?

Check SRV registration, locator response, clocks and domain connectivity. A host lookup cannot choose a working directory service.

### 48 · Why might DNSSEC validation fail for a known site?

A broken trust chain, expired signature or incorrect clock can invalidate data. Inspect time and signing evidence before weakening policy.

### 49 · Can you restore AD DNS from a text export alone?

It can help reconstruct values but lacks directory permissions and replication state. Use an appropriate tested AD recovery plan.

### 50 · What evidence closes a DNS incident?

Record the original symptom, resolver and response, the exact change and a repeat from the affected client. Include both successful DNS and application checks where available.

[Contents](#contents)

<a id="section-project"></a>

**Project**

## Capstone · open a branch office

> Brief • A small firm needs one memorable file name and a route to a partner. Deliver working DNS answers and a short fault report. No live file server is required.

**TEST01 · .50 → DNS01 · .30 → DNS02 · .31**

Use DNS-PRIVATE, /24, blank gateway and the original adapter plan. Start with your existing zones. Inspect before creating anything. Reuse correct objects. If starting clean, follow Days 05–07 using the same names.

### Acceptance requirements

| Office name | Expected result |
|---|---|
| fs01.office.test | A → 192.168.50.40 |
| files.office.test | Alias → fs01.office.test |
| 192.168.50.40 | PTR → fs01.office.test |
| pc.branch.test | Conditional route to .31 → .61 |
| pc.partner.test | Default route to .31 → .62 |

1. Prepare an inventory of assigned and reserved addresses. Verify role state on both servers. Configure TEST01 to use DNS01 only.

2. In DNS Manager build or confirm the office primary and reverse zone. Add the host, pointer and alias. Document why automatic updates stay disabled.

3. Prepare the two upstream zones on DNS02. Prove direct answers. Configure the branch route and the general forwarder. Document each rule separately.

4. Check transfer restrictions and record the SOA serial. Do not leave a secondary or stub on DNS02 for this project. Preserve the working configuration.

5. Simulate a ticket by repeating the Day 10 client fault. Record symptom, default and explicit server results, one correction and an after-test. Restore TEST01 even if interrupted.

> Submit the five results, rule settings and fault report. Passing DNS tests do not imply a file share exists. Compare your work with the independent answer section after completing the assessment.

[Contents](#contents)

<a id="section-checks"></a>

**Checks**

## Lab validation and administration

### Independent validation • use a fresh TEST01 shell

- [ ] Confirm the active network is DNS-PRIVATE. Check .50, mask 255.255.255.0, no gateway and resolver .30. Confirm DNS02 uses .31.

- [ ] Check both DNS services and verify office.test is primary on DNS01. Confirm the expected SOA and NS entries are present.

- [ ] Test the five project names or addresses through the normal client path. Repeat directly against the intended server. Save both answers.

- [ ] Confirm branch.test has its own conditional rule. Verify the default list separately. A matching response alone cannot identify the route.

- [ ] Inspect dynamic updates and transfer settings. Confirm no unrestricted transfers and no accidental scavenging changes.

- [ ] Verify temporary .99 is gone. Record the corrected query and any unexpected findings. Leave the original AD switch unchanged.

### DNS administration checklist

- [ ] Before a change, record the zone, server, owner, TTL, dependencies, prior values, approvals and recovery method. Preserve a verified backup.

- [ ] At change time, confirm the correct authority, modify one item and check both record data and affected clients. Allow for existing TTLs.

- [ ] On routine review, inspect service health, error logs, replication or transfer status, upstream reachability and unexpected changes.

- [ ] Review updater permissions, lease behavior and timestamps together. Do not delete records on age alone. Check signature lifetime if signing is deployed.

- [ ] After recovery, compare expected records and access settings with inventory. Document who verified the result and when.

> Evidence template • Date, machine, question, resolver, expected answer, observed answer, change, rollback and retest. Label unperformed checks as pending.

## Ten-day progress and final assessment

### Mark each skill when you can demonstrate it

- [ ] 01 · Distinguish a PC address, its DNS server and the destination.

- [ ] 02 · Draw the three referrals or answers and calculate remaining TTL.

- [ ] 03 · Choose a writable source, copy or stub for a branch.

- [ ] 04 · Read priority, weight, target and port in a service record.

- [ ] 05 · Verify addresses, DNS role, service state and console access.

- [ ] 06 · Create and verify forward, alias and reverse records.

- [ ] 07 · Test both routes independently and explain timeout behavior.

- [ ] 08 · Trace discovery on paper or inspect the existing AD lab.

- [ ] 09 · Explain registration ownership and review cleanup safeguards.

- [ ] 10 · Reproduce one fault, reverse it and document the evidence.

### Final assessment • one point per item

1. Which machine should TEST01 ask for pc.branch.test?

2. A 600-second answer is 240 seconds old. What remains?

3. Which zone copy needs no complete host list?

4. What does 10 mean in an MX record?

5. What address belongs to FS01 and which to DNS01?

6. Write the complete reverse owner of 192.168.50.40.

7. Why can branch.test still resolve after its rule is removed?

8. Which transport does DC Locator use for an LDAP ping?

9. Why can a DHCP updater fail while its client has a valid lease?

10. Does a successful TCP handshake prove a working DNS answer?

> Score your first attempt separately from the practical work. Revisit the matching day for each missed item, then explain it without notes.

[Contents](#contents)

<a id="section-answers"></a>

**Answers**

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

[Contents](#contents)

<a id="section-glossary"></a>

**Glossary**

## Terms you will see in DNS Manager

| Term | Meaning in this course |
|---|---|
| AD DS | Active Directory Domain Services, the directory behind the domain. |
| Authority | Server that holds official data for a zone. |
| Cache | Temporary local store of prior answers or failures. |
| DC | Domain controller providing directory services. |
| Delegation | Parent’s referral to the servers responsible for a child. |
| DHCP | Dynamic Host Configuration Protocol, used to lease settings. |
| Dynamic update | A request to add or change DNS data automatically. |
| FQDN | Complete DNS name down to the root. |
| Forwarder | Upstream server selected to resolve other names. |
| Glue | Address information supplied to reach a delegated server. |
| IPv4 / IPv6 | Two address families using 32 and 128 bits respectively. |
| LDAP | Lightweight Directory Access Protocol for directory access. |
| Owner name | The DNS name described by a record, distinct from its security owner. |
| Port | A numbered service endpoint within a transport protocol. |
| Recursion | Finding a final answer on the requester’s behalf. |
| Resolver | Component that looks up information for a client. |
| Root hints | Starting addresses for reaching DNS root servers. |
| Scavenging | Removal of eligible stale DNS records. |
| Suffix | Domain text that can complete an unqualified host name. |
| TCP / UDP | Connection-oriented transport and datagram transport. |
| TTL | Time to live, the cache lifetime in seconds. |
| Zone | A managed portion of the DNS namespace. |

> For individual record types, use the Day 04 table. For diagnostic response codes, return to Day 10 and the troubleshooting cases.

[Contents](#contents)

<a id="section-read"></a>

**Read**

## Sources and educational use

### Microsoft Learn · configuration

[Install and configure DNS Server](https://learn.microsoft.com/en-us/windows-server/networking/dns/quickstart-install-configure-dns-server)

[Manage zones, primary and secondary copies](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-dns-zones)

[Manage resource records and compare PowerShell examples](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-resource-records)

[DNS zone types, replication and delegation](https://learn.microsoft.com/en-us/windows-server/networking/dns/zone-types)

[Forwarders and conditional forwarder timeouts](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/forwarders-resolution-timeouts)

### Microsoft Learn · directory, maintenance and tools

[How domain controllers are located](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)

[Dynamic DNS update and DHCP interaction](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update)

[Aging and scavenging](https://learn.microsoft.com/en-us/windows-server/networking/dns/aging-scavenging)

[DNSSEC and validation](https://learn.microsoft.com/en-us/windows-server/networking/dns/dnssec-overview)

[DNS logging and diagnostics](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-logging-and-diagnostics)

[Add-DnsServerPrimaryZone](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone)

[Export-DnsServerZone](https://learn.microsoft.com/en-us/powershell/module/dnsserver/export-dnsserverzone)

[Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname)

### Daily Tech Learning · Active Directory Bonus 02

Prepared by Nisar Muhammad · @nisarmohammed. Original educational text and illustrations are licensed under Creative Commons Attribution 4.0 International. Credit the author, link the license and identify changes. Third-party marks and linked documentation remain with their owners.

[CC BY 4.0 · terms and attribution](https://creativecommons.org/licenses/by/4.0/)

> For isolated learning only. Steps are documentation-reviewed, not runtime-tested. Illustrations are teaching diagrams, not captured screens. Interface wording can vary by build. Provided as is without warranty.

[Contents](#contents)
