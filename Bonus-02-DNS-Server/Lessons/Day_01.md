# Day 01 · What Is DNS?

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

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
