# Day 04 · Understanding DNS Records

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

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
