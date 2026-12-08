# Learn DHCP Server

Prepared by Nisar Muhammad · @nisarmohammed · v1.1.0

## Two-VM validation record

Date: __________  Learner: __________

| Check | Expected | Actual / action |
|---|---|---|
| Isolated switch | Both lab NICs on the same closed network; no competing DHCP or gateway | |
| DC01 baseline | 192.168.50.10 / 255.255.255.0, DNS 192.168.50.10, static | |
| Role, service, authorization | Installed, Running, dc01.ad.example.com at 192.168.50.10 | |
| Scope | AD-LAB-SCOPE / 192.168.50.0, .100–.200, exclude .190–.200, eight days | |
| Options | 006 192.168.50.10; 015 ad.example.com; 003 absent at both levels | |
| CLIENT01 lease | Automatic IP and DNS, matching server lease, blank gateway | |
| DNS and AD | Internal DNS responds, LDAP SRV advertises DC01, nltest succeeds | |
| Reservation | Check .150 free first. Renew locally and verify address/ClientId | |

## Final practical lab and validation checklist

### Complete the original two-VM lab

1. Record the isolated network, adapter names, existing IP settings and absence of a competing server. Verify the static DC01 address and DNS.
2. Confirm the role, service and AD authorization. Record DC01 name, IP and actual state.
3. Verify AD-LAB-SCOPE, mask, exclusions and eight-day lease. Verify option inheritance at both levels and activate after setting DNS. Check that no router option is supplied.
4. Switch CLIENT01 to automatic IP and DNS. Capture an example lease and cross-check the server’s matching entry.
5. Add the .150 reservation after checking availability. Renew from the local VM console and record the actual assignment.
6. Check DNS and Active Directory location on CLIENT01. Record the DNS server, SRV target and the controller located.
7. Use the troubleshooting cases as tabletop exercises. Document evidence before suggesting a corrective action. Relay, failover, restore and migration are separate exercises.

### Record expected versus actual

- DC01 remains static at 192.168.50.10/24. DHCP Server service is Running and the authorization list names dc01.ad.example.com.
- The scope ID is 192.168.50.0, active after configuration, with 90 initially leasable addresses before leases/reservations and exclusions .190–.200. The lease duration is eight days.
- CLIENT01 receives internal DNS 192.168.50.10 and ad.example.com as the DHCP DNS suffix, with no default gateway. After successful reservation it receives 192.168.50.150.
- `nslookup` uses the intended internal DNS and SRV answers identify the domain controller. `nltest` locates a controller in ad.example.com. If a DNS apex result differs, evaluate it separately from the SRV and locator tests.

