# Day 03 · Understanding DNS Zones

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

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
