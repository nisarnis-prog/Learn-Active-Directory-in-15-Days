# Interview practice · 50 questions

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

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
