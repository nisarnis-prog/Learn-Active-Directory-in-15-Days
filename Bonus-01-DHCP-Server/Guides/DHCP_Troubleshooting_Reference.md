# Learn DHCP Server

Prepared by Nisar Muhammad · @nisarmohammed · v1.1.0

## Real-world troubleshooting scenarios

Record the time, affected adapter, VLAN and number of clients. Start with read-only commands. Run client commands on CLIENT01 and server commands on DC01, or the equivalent hosts in a separate advanced lab. The findings below are examples. For a production incident, establish scope and impact before writing configuration or interrupting a lease.

### 01 · Windows receives 169.254.x.x

- **Symptom and cause** — An APIPA address (IPv4 link-local, 169.254.0.0/16) suggests Windows did not obtain a usable DHCP lease. The cable, virtual switch, DHCP service or active pool might be unavailable.
- **Diagnose** — Use client `ipconfig /all` and `Get-NetAdapter` in PowerShell. Look for DHCP Enabled Yes, APIPA or disconnected media. On DC01 check `Get-Service DHCPServer`, authorization and scope statistics.
- **Resolve and verify** — Confirm the active adapter is connected to the isolated switch. Check service, authorization, scope state and free addresses in that order. On the local console renew and expect a valid scope IP and matching lease. In production confirm the affected segment before touching the switch.

### 02 · DHCP Server service stopped

- **Symptom and cause** — Multiple clients cannot renew and `Get-Service DHCPServer` shows Stopped. Maintenance, a service error or dependency failure may be responsible.
- **Diagnose** — On the server check the service, DHCP Server events, System events and scheduled change records. Identify the first relevant failure.
- **Resolve and verify** — Address the actual failure. Start the service when the operating plan calls for it. Verify Running, authorization and a pilot renewal. Avoid repeated restarts that hide evidence and interrupt other scopes.

### 03 · Service running but server unauthorized

- **Symptom and cause** — The role is present but leases are unavailable. The authorization entry might be absent, wrong, or unreadable.
- **Diagnose** — On DC01 run `Get-DhcpServerInDC` and check DHCP events. On CLIENT01 check AD SRV resolution. Compare the recorded server identity with the static NIC address.
- **Resolve and verify** — Restore access to AD or correct authorization with delegated rights. Re-query the list and verify a lease. Coordinate replication and duplicate-entry review before deleting anything.

### 04 · Valid scope configured but inactive

- **Symptom and cause** — The scope exists but has never been activated or was intentionally taken offline.
- **Diagnose** — On DC01 run `Get-DhcpServerv4Scope -ScopeId 192.168.50.0`. Expect State Inactive in this failure.
- **Resolve and verify** — Confirm the address plan and options, then activate the intended lab scope. Renew a pilot client and match its lease. In production first check for another server intentionally serving that subnet.

### 05 · Pool exhausted

- **Symptom and cause** — Existing clients communicate but new clients fail. Leases, reservations or exclusions may consume capacity.
- **Diagnose** — On DC01 use `Get-DhcpServerv4ScopeStatistics`, then inspect Address Leases, Reservations and exclusions. Look for zero free addresses or unusually high utilization.
- **Resolve and verify** — Reconcile utilization with the IP inventory and investigate abnormal demand. Plan safe pool growth or lease policy adjustment within capacity. Verify positive free capacity and pilot activation. Avoid deleting active leases to create room.

### 06 · Client gets an address but AD fails

- **Symptom and cause** — A valid IPv4 lease accompanies a failed domain lookup. The client may have the wrong DNS server or missing suffix.
- **Diagnose** — Use `ipconfig /all`, `nslookup ad.example.com`, and `nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com`. An external resolver or missing private records is a key finding.
- **Resolve and verify** — Check option 006, option 015 and adapter DNS mode. Correct the source, renew the pilot client, and verify SRV plus `nltest /dsgetdc:ad.example.com`. Assess other inheriting scopes before changing defaults.

### 07 · Unexpected gateway on the isolated network

- **Symptom and cause** — CLIENT01 shows a default gateway. It could come from server-level option 003, another adapter, a policy, or another DHCP server.
- **Diagnose** — Identify the affected adapter and DHCP server in `ipconfig /all`. On DC01 query `Get-DhcpServerv4OptionValue` with and without `-ScopeId 192.168.50.0`.
- **Resolve and verify** — Trace the value to its exact level. Remove the unintended lab setting or correct the adapter placement. Renew and confirm a blank gateway on the lab NIC. Avoid removing a shared production gateway.

### 08 · Wrong DHCP server in client output

- **Symptom and cause** — The client receives an unexpected subnet, DNS server or DHCP server. The VM may be bridged or a competing DHCP device may have answered.
- **Diagnose** — Use `ipconfig /all`, hypervisor network settings and authorized DHCP list. Compare replies in an authorized local capture if necessary. The AD list does not enumerate all possible responders.
- **Resolve and verify** — Reattach the VM to the intended virtual network or have the network owner isolate the confirmed unauthorized source. Verify DC01 supplies the next pilot lease. Preserve evidence and avoid disrupting legitimate upstream ports.

### 09 · Reservation ignored

- **Symptom and cause** — CLIENT01 renews to a different address after .150 was reserved. The reservation may use the wrong client ID, adapter or scope.
- **Diagnose** — Compare the active adapter’s Physical Address, the lease ClientId and `Get-DhcpServerv4Reservation -ScopeId 192.168.50.0`. Look for mismatched identifiers or conflicting use.
- **Resolve and verify** — Correct the mapping after confirming .150 is free. Release/renew only at the local disposable client console. Confirm the renewed .150 lease and preserved DNS. Do not remove an unrelated client’s assignment.

### 10 · Reservation collides with an existing lease

- **Symptom and cause** — Reservation creation fails or another device currently uses the planned address.
- **Diagnose** — On DC01 query `Get-DhcpServerv4Lease -IPAddress 192.168.50.150` and the reservation list. Compare client IDs and consult the static-IP inventory. A failed ping alone does not prove an IP is free.
- **Resolve and verify** — If the lease belongs to the intended client, consider converting that lease. Otherwise coordinate a planned release or choose a free candidate in the appropriate subnet. Verify only the intended client gets the address. Protect existing production connectivity.

### 11 · Duplicate address or declined lease

- **Symptom and cause** — DHCP shows BAD_ADDRESS or the client reports an address conflict. An overlapping static assignment or second allocator may exist.
- **Diagnose** — Compare Address Leases, exclusions and inventory. Review DHCP audit/events and approved switch or ARP observations for the affected subnet.
- **Resolve and verify** — Identify the other device and correct the assignment or exclusion. Verify conflict events stop and a pilot client leases successfully. Keep evidence and avoid clearing declined entries until the underlying conflict is resolved.

### 12 · One routed VLAN cannot lease

- **Symptom and cause** — Local clients lease successfully but a remote VLAN does not. The helper, relay interface, routing/ACLs or subnet scope may be wrong.
- **Diagnose** — On the extended server check `Get-DhcpServerv4Scope` and inspect the intended remote scope. Verify client VLAN, eligible helper destination and giaddr. A request absent at the server points toward the path.
- **Resolve and verify** — Correct the affected helper/route or the matching scope under change control. Renew one VLAN pilot and verify the corresponding scope lease and gateway. Leave working VLAN paths intact.

### 13 · Renewal fails before expiry

- **Symptom and cause** — A client still has a working lease but `ipconfig /renew` fails. The original server or the unicast path may be unavailable.
- **Diagnose** — Compare Lease Obtained and Expires in `ipconfig /all`, server events and interface reachability. Later rebinding may reach another eligible server in an extended failover environment.
- **Resolve and verify** — Restore the valid path or approved failover service. Recheck lease expiry after renewal. Avoid releasing a working production lease as a first step.

### 14 · Failover partners disagree

- **Symptom and cause** — The partners show different state or recently edited options. Communication or manual scope replication may be missing.
- **Diagnose** — On both extended servers check `Get-DhcpServerv4Failover` and option values. Test partner TCP 647 and review failover events and time synchronization.
- **Resolve and verify** — Repair connectivity, then replicate from the known authoritative configuration after comparison. Verify Normal on both partners, matching options and a pilot renewal. Avoid premature Partner Down transitions or blindly replicating from the wrong side.

### 15 · DNS records stale or missing after a lease change

- **Symptom and cause** — Lease and address are correct but hostname or reverse results lag. The zone, update policy, credential or record owner may block the write.
- **Diagnose** — Query forward and reverse DNS, inspect DHCP DNS settings and events, and compare the affected record’s ownership with the expected updater.
- **Resolve and verify** — Correct zone/credential/policy or repair ownership under DNS change control. Renew the test client and check updated A and PTR where configured. Keep secure updates enabled and avoid deleting unrelated records.

### 16 · Restore or migration looks complete but clients fail

- **Symptom and cause** — Imported scopes exist but the new host does not lease or DNS updates fail. Relay targets, bindings, authorization or un-restored credentials may differ.
- **Diagnose** — Compare `Get-Service DHCPServer`, `Get-DhcpServerInDC`, `Get-DhcpServerv4Binding`, scoped options and logs with the pre-cutover inventory.
- **Resolve and verify** — Correct the specific difference and validate on a pilot client. If rollback is required, isolate the target and reconcile leases created since cutover before returning service to the source.
