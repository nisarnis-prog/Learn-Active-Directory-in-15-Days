# Learn DHCP Server

Prepared by Nisar Muhammad · @nisarmohammed · v1.1.0

## Command reference and glossary

### CLIENT01 · Command Prompt

- `ipconfig /all` — Check the active lab adapter’s DHCP status, address, mask, gateway, DNS, suffix, DHCP server, MAC and lease timestamps. An unexpected DHCP server points to a competing responder or wrong network.
- `ipconfig /release` — Drops DHCP settings on eligible adapters. If multiple adapters are enabled, specify the adapter name following the command. Run from the local lab console.
- `ipconfig /renew` — Requests updated DHCP settings. Follow with `ipconfig /all` and inspect scope lease and events if it times out.
- `nslookup ad.example.com` — Query the domain name using the selected DNS server. Expect internal resolver 192.168.50.10. If only the zone apex response fails, check the zone and consult the independent SRV test.
- `nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com` — Expect an LDAP SRV answer for DC01 and port 389. Check internal DNS, the locator records and DNS registration if missing.
- `nltest /dsgetdc:ad.example.com` — Expect a controller such as DC01, the correct domain, and success. If it fails, check AD DNS, connectivity and time.

### DC01 · Windows PowerShell

- `Get-Service DHCPServer` — Check service status. Expect Running after successful deployment. If stopped, review service and event evidence before starting.
- `Get-DhcpServerInDC` — Check AD authorization. Expect DC01 FQDN and 192.168.50.10. Check permissions, DNS and AD access if missing.
- `Get-DhcpServerv4Scope -ScopeId 192.168.50.0` — Check mask, range, lease duration and state.
- `Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.50.0` — Check free and used capacity. Investigate when free count reaches zero unexpectedly.
- `Get-DhcpServerv4Lease -ScopeId 192.168.50.0` — Match CLIENT01’s lease and ClientId. Use `-IPAddress` instead of `-ScopeId` to check one address.
- `Get-DhcpServerv4Reservation -ScopeId 192.168.50.0` — Verify the binding for 192.168.50.150.
- `Get-DhcpServerv4OptionValue` — Server-level configured options. Run again with `-ScopeId 192.168.50.0` for scoped options. Check both for unintended 003.
- `Get-DhcpServerv4Binding` — Check server-side interface bindings. Match the isolated NIC.

### Extended DHCP servers · Windows PowerShell

- `Get-DhcpServerv4Failover` — Review partner state, mode and relationships.
- `Invoke-DhcpServerv4FailoverReplication` — Replicate configuration from the selected authoritative partner. Limit to the intended relationship or scopes.
- `Backup-DhcpServer` and `Restore-DhcpServer` — Native database backup and restoration workflow.
- `Export-DhcpServer` and `Import-DhcpServer` — Transfer configuration and, with `-Leases`, lease data through XML.

### Glossary

- **Scope** — Configuration and pool for an IPv4 subnet. **Scope ID** is the subnet’s network address.
- **Lease** — Time-limited address allocation. **Exclusion** — Address or range withheld from automatic pool allocation. **Reservation** — Predictable assignment for a particular client ID.
- **DORA** — Discover, Offer, Request and Acknowledge, a common initial allocation sequence.
- **APIPA** — Windows self-assigned IPv4 link-local addressing when no valid lease is obtained.
- **Relay / giaddr** — Forwarding agent and the gateway-address field used to identify the originating client subnet.
- **T1 / T2** — Renewal and rebinding times. **MCLT** — Failover lease-extension limit relative to what the partner knows.
- **SRV** — DNS service record, used by AD to locate services. **A / PTR** — Forward address and reverse pointer records.
- **DHCP snooping** — Managed-switch controls that restrict DHCP responses according to port trust and platform capabilities.
