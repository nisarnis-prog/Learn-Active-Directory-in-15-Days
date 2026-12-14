# Checklists and final assessment

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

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
