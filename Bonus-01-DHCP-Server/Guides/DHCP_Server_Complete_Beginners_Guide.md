# Learn DHCP Server

**Complete Beginner’s Guide · Active Directory Bonus 01**

From Zero Knowledge to Hands-on Practice

Prepared by Nisar Muhammad · Instagram @nisarmohammed

![Learn DHCP Server guide cover](DHCP_Guide_Cover.png)

The core exercises use DC01 and CLIENT01 on one isolated virtual network. Run Windows client commands in a local Command Prompt unless specified. Use elevated PowerShell on DC01 for DHCP role and configuration changes. Commands and output fragments are illustrative and were reviewed against documentation. Run each check in your own lab and record its actual result.

**Version v1.1.0 · Publication date 8 December 2026**

## Revision history

- **v1.1.0 · 8 December 2026.** Updated illustrations, separated GUI steps from PowerShell alternatives, expanded first-use terms, and added a printable lab checklist.
- **v1.0.0 · 8 December 2026.** Initial edition of the 23-chapter guide.

## Educational disclaimer

The procedures are for isolated learning environments. Use approved change control and recovery procedures before applying them to production. Expected outputs are illustrative.

**Core lab:** DC01 and CLIENT01. **Extended labs:** use separate infrastructure in Chapters 12–17 as specified.

## Contents

- [01. Introduction to DHCP](#chapter-01)
- [02. Static IP vs Dynamic IP](#chapter-02)
- [03. DORA process, DHCP messages and UDP ports](#chapter-03)
- [04. Lab prerequisites and network architecture](#chapter-04)
- [05. Install DHCP Server on Windows Server 2025](#chapter-05)
- [06. Authorize DHCP in Active Directory](#chapter-06)
- [07. Create and configure DHCP scopes](#chapter-07)
- [08. DHCP options and DNS integration](#chapter-08)
- [09. Configure and test Windows clients](#chapter-09)
- [10. DHCP reservations, exclusions and lease management](#chapter-10)
- [11. Lease renewal, rebinding, T1 and T2](#chapter-11)
- [12. DHCP relay and multiple VLANs](#chapter-12)
- [13. Managing multiple DHCP scopes](#chapter-13)
- [14. DHCP failover and high availability](#chapter-14)
- [15. Secure DNS dynamic updates](#chapter-15)
- [16. DHCP backup and restoration](#chapter-16)
- [17. DHCP server migration](#chapter-17)
- [18. PowerShell administration](#chapter-18)
- [19. Real-world troubleshooting scenarios](#chapter-19)
- [20. Production security and best practices](#chapter-20)
- [21. Final practical lab and validation checklist](#chapter-21)
- [22. Command reference and glossary](#chapter-22)
- [23. Official Microsoft documentation references](#chapter-23)

<a id="chapter-01"></a>

## 01. Introduction to DHCP

![Client requests DHCP settings and receives a lease](DHCP_Lease_Flow_v110.png)

### Learn what a lease provides

Dynamic Host Configuration Protocol (DHCP) gives a device an Internet Protocol version 4 (IPv4) address, subnet mask and lease duration. It can also send configuration such as DNS servers, a DNS suffix and a default gateway. A lease is a time-limited allocation. The server tracks which addresses it has issued so it can allocate other addresses to other clients.

In a small office, static addressing means entering settings separately on every computer. A DHCP server centralizes address allocation and common settings. A router forwards traffic between networks, Domain Name System (DNS) resolves names, and Active Directory authenticates users and computers. DHCP supplies settings those services may depend on.

### Practice and check

List the settings a PC needs to reach another device on the same subnet. In this lab it needs an address and mask for local IP communication, plus internal DNS to locate AD services by name. The lab has no gateway. Verify that you can distinguish a DHCP server, a DNS server and a router even when several roles share a machine.

<a id="chapter-02"></a>

## 02. Static IP vs Dynamic IP

### Choose the appropriate address assignment

A manually configured static address stays in place until an administrator changes it. A dynamically assigned address is issued for a lease period and may change. A reservation also uses DHCP, but ties an address to a specific client identifier. Windows clients commonly use the adapter Media Access Control (MAC) address as the basis for that identifier.

- DC01 retains static IPv4 192.168.50.10, mask 255.255.255.0 and DNS 192.168.50.10 throughout.
- CLIENT01 starts static at 192.168.50.20 with the same mask and DNS. Switch only its lab adapter to automatic IP and DNS in [Chapter 09](#chapter-09).
- The pool starts at 192.168.50.100, so neither initial static address overlaps it. Keep a record of all static assignments outside the pool or explicitly excluded.

### Practice and check

On each VM, run `ipconfig /all`. Locate the active adapter, DHCP Enabled, IPv4, mask and DNS. Both initially show DHCP Enabled No on the relevant adapter. A different active adapter or multiple virtual NICs can make the first displayed address misleading. Identify interfaces by adapter name and virtual switch before changing settings.

<a id="chapter-03"></a>

## 03. DORA process, DHCP messages and UDP ports

![Discover and Request go to the server. Offer and Acknowledge go to the client.](DHCP_DORA_v110.png)

### Follow a new lease

DORA stands for Discover, Offer, Request and Acknowledge (ACK).

The client listens on User Datagram Protocol (UDP) port 68. The server listens on UDP 67. A client without an address initially broadcasts Discover on its local network. Offer and ACK delivery can vary with client state, flags and relay behavior. The initial Request selects an offer and informs other responding servers which offer was accepted.

- **Discover** looks for servers. **Offer** proposes an address and settings.
- **Request** selects a lease, verifies a previous address or renews a current lease, depending on client state.
- **ACK** confirms the lease or acknowledges an Inform with settings. **NAK** rejects invalid address use and can cause the client to restart acquisition.
- **Decline** reports a detected address conflict. **Release** relinquishes the lease. **Inform** asks for options when the client already has an address and does not need a lease.

### Practice and check

Trace who sends each message. If a supported capture facility is available in the isolated lab, start a local capture before [Chapter 09](#chapter-09) and observe DHCP traffic only on the lab adapter. Request plus ACK without Discover can be normal during renewal. If Discover has no Offer, check the switch, relay where applicable, server state and scope capacity before changing the client.

<a id="chapter-04"></a>

## 04. Lab prerequisites and network architecture

![DC01 and CLIENT01 share an isolated private switch](DHCP_Lab_Diagram_v110.png)

### Confirm the baseline

Use a Hyper-V Private Switch or VirtualBox Internal Network. Attach both VMs to the same isolated network. Ensure hypervisor DHCP and other DHCP servers do not serve that network. Use a local console on each VM. DC01 already runs Active Directory Domain Services (AD DS) and DNS on Windows Server 2025. CLIENT01 runs Windows 11 Pro and is joined to ad.example.com. The domain’s NetBIOS name is AD.

DC01 hosts DHCP in this exercise to keep the lab small. Production architecture should evaluate dedicated member servers, fault domains, least privilege and change control. Chapters 12–17 use separate example infrastructure where needed and must not change the original lab.

### Validate before installing

1. In the hypervisor confirm both lab adapters use the same private network. Check that no adapter is bridged to another DHCP network.
2. On DC01 and CLIENT01 run `ipconfig /all`. Check the baseline addresses and blank gateway.
3. On CLIENT01 run the following. The service locator (SRV) answer should identify DC01 as a Lightweight Directory Access Protocol (LDAP) endpoint. DC Locator should select a controller in ad.example.com.

```text
nslookup ad.example.com
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com
nltest /dsgetdc:ad.example.com
```

A failed SRV lookup calls for checking the client’s DNS server and the DNS zone first. If SRV resolves but DC Locator fails, check reachability, AD service health, time and the domain controller’s advertised records. Record the pre-change results.

<a id="chapter-05"></a>

## 05. Install DHCP Server on Windows Server 2025

![Simplified Server Manager installation choices](DHCP_Server_Manager_v110.png)

### GUI · Add the role on DC01

Verify the static address and use an account allowed to install roles. In **Server Manager > Manage > Add Roles and Features**, proceed past the welcome screen, choose **Role-based or feature-based installation**, select DC01, check **DHCP Server**, and choose **Add Features** for the management tools. Accept the needed defaults, review the confirmation, select **Install**, verify success and close. Continue with post-install configuration in [Chapter 06](#chapter-06).

### Alternative · Install using Windows PowerShell

Use one installation method. Run the following commands on DC01.

```powershell
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Get-WindowsFeature -Name DHCP
Get-Service DHCPServer
```

`-Name DHCP` selects the role and `-IncludeManagementTools` adds the console and management components. Expect Installed for the feature. Inspect service state separately. Installation success does not establish AD authorization or an active scope.

### Practice and check

Save the feature and service results. Confirm DHCP appears under Server Manager Tools. If installation fails, record the result and review Server Manager and Windows servicing events, available disk and pending servicing operations before retrying. Verify DC01 still has 192.168.50.10 and no gateway.

<a id="chapter-06"></a>

## 06. Authorize DHCP in Active Directory

![Simplified DHCP authorization workflow in Server Manager](DHCP_Authorization_v110.png)

### GUI · Register the DHCP server in Active Directory (AD)

Use Enterprise Admin or appropriately delegated authorization rights. In Server Manager, open notifications and select **Complete DHCP configuration**. Review the credentials, commit, check the results and close. The DHCP post-install wizard also creates local DHCP security groups as needed. Open `dhcpmgmt.msc` and check the authorized-server list.

### Alternative · Authorize using Windows PowerShell

Run the authorization command only if the GUI wizard has not authorized DC01. Use the verification commands after either method.

```powershell
Add-DhcpServerInDC -DnsName dc01.ad.example.com -IPAddress 192.168.50.10
Get-DhcpServerInDC
Get-Service DHCPServer
```

Use the first command as an authorization alternative when needed, rather than as a required duplicate after the wizard. Its parameters identify the server in AD. If handling post-installation manually, consult the Microsoft deployment procedure for the separate security-group and notification steps.

### Practice and check

Expect an authorized entry containing 192.168.50.10 and dc01.ad.example.com, with the service available for leasing after scope activation. If the entry is absent, verify permissions, the name/IP pair, AD DNS and replication. If the entry exists but the service reports unauthorized, examine DHCP Server events and verify access to AD. Do not remove directory entries without confirming ownership. AD authorization limits participating Windows DHCP servers. Switch-level controls are needed to mitigate other rogue DHCP devices.

<a id="chapter-07"></a>

## 07. Create and configure DHCP scopes

![Simplified New Scope Wizard for the isolated lab](DHCP_Scope_Wizard_v110.png)

### GUI · Build the inactive scope

A scope represents one IPv4 subnet with an allocation range, exclusions, lease settings and options. DC01 must be authorized and retain its static address outside the pool.

1. In `dhcpmgmt.msc`, expand DC01, right-click **IPv4**, and select **New Scope**.
2. Enter AD-LAB-SCOPE. Set start 192.168.50.100, end 192.168.50.200 and mask 255.255.255.0.
3. Add the inclusive exclusion 192.168.50.190–192.168.50.200. Set the lease to 8 days.
4. Choose to configure options later and finish with the scope inactive. [Chapter 08](#chapter-08) sets options and activates it.

### Alternative · Create the inactive scope using PowerShell

Run these commands on DC01 if you did not create AD-LAB-SCOPE in the wizard.

```powershell
Add-DhcpServerv4Scope -Name AD-LAB-SCOPE -StartRange 192.168.50.100 `
  -EndRange 192.168.50.200 -SubnetMask 255.255.255.0 `
  -LeaseDuration (New-TimeSpan -Days 8) -State InActive
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.50.0 `
  -StartRange 192.168.50.190 -EndRange 192.168.50.200
Get-DhcpServerv4Scope -ScopeId 192.168.50.0
Get-DhcpServerv4ExclusionRange -ScopeId 192.168.50.0
```

`ScopeId` is the network address, not the pool start. The inclusive pool contains 101 addresses. Eleven are excluded, leaving 90 initially available before reservations, leases, or declined addresses.

### Practice and check

Verify State Inactive, the 8-day duration and the exact exclusion. If the wizard rejects the range, derive the /24 network address and check for a duplicate or overlapping scope. Keep CLIENT01 static until the next two chapters.

<a id="chapter-08"></a>

## 08. DHCP options and DNS integration

![Simplified Scope Options with DNS configured and router unconfigured](DHCP_Scope_Options_v110.png)

### GUI · Configure options and check inheritance

Scope options supplement the address and mask. Option 006 lists DNS servers. Option 015 supplies the connection-specific DNS domain. Option 003 supplies a router when the network has one. AD clients use internal DNS because it serves domain controller locator records. Public DNS queried directly cannot answer for this private AD zone.

In DC01’s DHCP console, expand **IPv4 > AD-LAB-SCOPE**. Right-click **Scope Options > Configure Options**. Enable 006 and add 192.168.50.10, enable 015 and enter ad.example.com, then select OK. Inspect **Server Options** as well as **Scope Options** for 003. Leave 003 unset at both levels, then right-click the scope and select **Activate**.

### Alternative · Configure and activate using PowerShell

On DC01, compare the two option queries before running the final activation command.

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.50.0 `
  -DnsServer 192.168.50.10 -DnsDomain ad.example.com
Get-DhcpServerv4OptionValue
Get-DhcpServerv4OptionValue -ScopeId 192.168.50.0
Set-DhcpServerv4Scope -ScopeId 192.168.50.0 -State Active
```

The unscoped query checks server-level options. Scope values override server defaults for the same option. Leaving a scope value unset can allow the server default to flow through. Where used, reservation- or policy-specific settings can also affect the result. These queries show values configured at each level, so inspect relevant policy and reservation settings separately and verify effective settings on CLIENT01. If 003 is present in this isolated lab, identify its source. Remove an unintended value only at the correct level after assessing who inherits it.

### Practice and check

Verify scope State Active, options 006 and 015 as specified, and no 003 at either level. Later check CLIENT01’s actual DHCP-supplied gateway and DNS. An unexpected gateway can also come from another adapter or another DHCP server. Trace its source before making changes.

<a id="chapter-09"></a>

## 09. Configure and test Windows clients

![Simplified CLIENT01 IPv4 Properties showing automatic IP and DNS settings](DHCP_Client_IPv4_v110.png)

### GUI · Switch CLIENT01 to automatic settings

Confirm the scope is active, verify the client has local console access, and record its original settings. Run `ncpa.cpl`, right-click the connected lab adapter, and open **Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties**. Select **Obtain an IP address automatically** and **Obtain DNS server address automatically**, then save and close.

### Alternative · Switch the lab adapter using Windows PowerShell

```powershell
# CLIENT01, elevated PowerShell. Check the adapter alias first.
Get-NetAdapter
Set-NetIPInterface -InterfaceAlias "Ethernet" -AddressFamily IPv4 -Dhcp Enabled
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
```

Replace Ethernet with the active lab adapter alias. The first change enables IPv4 DHCP and disables static IPv4 addressing on that interface. The second resets manually configured DNS to the interface defaults. Check resulting settings before proceeding.

```text
ipconfig /all
nslookup ad.example.com
nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com
nltest /dsgetdc:ad.example.com
```

### Read the evidence

Expect DHCP Enabled Yes, an available pool address such as 192.168.50.100, a 255.255.255.0 mask, DHCP and DNS server 192.168.50.10, suffix ad.example.com and a blank gateway on the lab adapter. Windows membership is unchanged. In the DHCP console on DC01 open **AD-LAB-SCOPE > Address Leases** and match the client address and identifier. Verify AD SRV records and DC Locator as in [Chapter 04](#chapter-04).

If CLIENT01 has an Automatic Private IP Addressing (APIPA) address, check the adapter VLAN/switch and scope state. If the lease is correct but AD fails, separate DNS server assignment, SRV answers and DC reachability into individual checks. Save the actual address in your validation record.

The following excerpts show what a successful acquisition might look like before creating the reservation. The IP address, lease dates, label spacing and display order vary.

```text
CLIENT01 · illustrative ipconfig /all fields
   Connection-specific DNS Suffix  . : ad.example.com
   DHCP Enabled. . . . . . . . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.50.100
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . :
   DHCP Server . . . . . . . . . . . : 192.168.50.10
   DNS Servers . . . . . . . . . . . : 192.168.50.10

Illustrative SRV result: port 389, target dc01.ad.example.com
Illustrative nltest result: DC \\DC01.ad.example.com
```

In the SRV result, an internal name server can appear as `Unknown` if its own reverse record is absent. Check the server address and answer before treating that label as a DNS failure.

<a id="chapter-10"></a>

## 10. DHCP reservations, exclusions and lease management

![Pool .100 to .200, exclusion .190 to .200, and CLIENT01 reservation .150](DHCP_Address_Pool_v110.png)

### GUI · Reserve 192.168.50.150 for CLIENT01

A dynamic lease is a time-limited allocation from eligible addresses. Exclusions prevent automatic leasing of addresses in the specified range. A reservation dedicates an address to a specific client ID. A reservation stays within the scope’s address range.

1. On CLIENT01 run `ipconfig /all`, and record the lab adapter’s Physical Address.
2. On DC01 inspect **Address Leases** and **Reservations**. Check that .150 is free and not manually assigned or excluded. If another client uses it, wait for a planned release or select a different free address in an independent practice lab. Keep .150 as the course example.
3. In the scope, right-click **Reservations > New Reservation**. Enter CLIENT01, 192.168.50.150 and the actual MAC address. Select **Add**.
4. At the local CLIENT01 console run the commands below in order. Release interrupts IPv4 connectivity. Match .150 and the client ID in Address Leases.

```text
ipconfig /release
ipconfig /renew
ipconfig /all
```

### Alternative · Create the reservation using Windows PowerShell

After using either method, run the release and renewal commands from the local CLIENT01 console as shown above.

```powershell
# DC01. Run the Add command only after confirming availability.
Get-DhcpServerv4Lease -ScopeId 192.168.50.0
Get-DhcpServerv4Reservation -ScopeId 192.168.50.0
$id = Read-Host "Enter the real CLIENT01 lab adapter MAC address"
Add-DhcpServerv4Reservation -ScopeId 192.168.50.0 `
  -IPAddress 192.168.50.150 -ClientId $id -Name CLIENT01
```

`ClientId` is the identity used by the DHCP server. Compare with the lease record if the expected MAC does not match, especially after a virtual NIC replacement. If converting a lease for the same client and IP, DHCP console **Add to Reservation** can preserve the existing binding. Investigate another client’s active lease before making changes. Never delete it just to force an immediate reservation.

### Practice and check

Capture the reservation and lease result separately. Expect .150, unchanged DNS, no gateway and no identity mismatch. A reservation entry alone does not prove the client actually obtained that address.

<a id="chapter-11"></a>

## 11. Lease renewal, rebinding, T1 and T2

![Lease timeline at T1, T2 and expiry for an eight-day lease](DHCP_Lease_Timeline_v110.png)

### Follow the timers

When the server does not supply different timer values, T1 is normally 50% of the lease and T2 is normally 87.5%. On an 8-day lease these are 4 days and 7 days respectively. At T1 the client normally unicasts a Request to its leasing server. If it cannot renew by T2 it broadcasts a Request so another eligible server can respond. A successful ACK refreshes the lease. At expiry without renewal the client must stop using the address and seek a valid lease.

### Practice and check

On CLIENT01 compare Lease Obtained and Lease Expires in `ipconfig /all`. Run `ipconfig /renew` to request renewal without deliberately releasing the lease. On DC01 compare the matching lease and expiry. A manual renewal demonstrates the request path, not automatic timer transitions. Observe those with a disposable separate lab and a short lease only if needed. If renewal fails but the lease remains valid, inspect connectivity to the server, firewall policy and DHCP events before the expiry window closes.

<a id="chapter-12"></a>

## 12. DHCP relay and multiple VLANs

![A VLAN 70 broadcast reaches the relay and is forwarded to DHCP in VLAN 60](DHCP_Relay_v110.png)

### Extended lab · Route DHCP across virtual local area networks (VLANs)

Use a separate lab with a routing VM or a VLAN-capable Layer 3 device, two isolated segments, and an authorized DHCP member server. For example, use 192.168.60.0/24 for an extended server segment and 192.168.70.0/24 for clients. A client broadcast normally stops at the Layer 3 boundary. A relay receives it on the client segment and forwards it to the configured server. Its gateway address field (giaddr) identifies the client subnet for pool selection. The relay sends the response back on that segment. An IP helper is a vendor term for a forwarding feature. Configure DHCP-specific forwarding when the platform permits it.

### Configure and validate

1. Set up routing and permitted DHCP traffic between the relay and server. Keep virtual network adapters and VLAN tagging consistent.
2. On a separate Windows relay, install **Remote Access > Routing**. In Routing and Remote Access, enable LAN routing. Under **IPv4 > General**, add **DHCP Relay Agent** as a new routing protocol. Add the client-facing interface under the relay agent and configure 192.168.60.10 in its properties. On a router, use its supported helper configuration on the client VLAN interface.
3. On DHCP-LAB create a scope for 192.168.70.0/24. If the router serves as gateway, set option 003 to 192.168.70.1 in this extended scope only. Set DNS to the extended environment’s internal DNS.
4. Renew a disposable client and verify it gets a 192.168.70.x lease. On DHCP-LAB run `Get-DhcpServerv4Lease -ScopeId 192.168.70.0`. Confirm that the lease appears in the correct scope.

If the server sees nothing for that VLAN, verify the interface, helper target and permitted UDP traffic. If the request reaches the server without an Offer, compare giaddr with the active subnet scope and verify capacity. Validate a second client segment before expanding deployment.

<a id="chapter-13"></a>

## 13. Managing multiple DHCP scopes

### Add one scope per routed subnet

Use the extended topology from [Chapter 12](#chapter-12). Document the network ID and mask, static infrastructure, range, exclusions, DNS, gateway and relay paths for each segment. A new scope is not a substitute for a relay. A scope with the wrong mask may give the client apparently valid addresses that cannot reach the required services.

In the DHCP console on DHCP-LAB create an inactive scope per subnet. Set its exclusions and options, verify inheritance, test the relay path and activate only after review. Example scope for VLAN 70 follows. Use a different non-overlapping range for any second routed subnet.

```powershell
Add-DhcpServerv4Scope -Name VLAN70 -StartRange 192.168.70.100 `
  -EndRange 192.168.70.170 -SubnetMask 255.255.255.0 -State InActive
Set-DhcpServerv4OptionValue -ScopeId 192.168.70.0 -Router 192.168.70.1
Get-DhcpServerv4Scope
Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.70.0
```

`Router` sets option 003 for this extended scope. Add the environment’s approved DNS options before activation. Statistics distinguish free and used capacity. An apparently wide address range can still be exhausted after exclusions, leased/reserved addresses and unavailable entries.

### Practice and check

Compare server defaults and each scope’s settings with an actual lease on each subnet. Keep shared DNS at server level only when every inheriting scope should receive it. Record capacity and growth thresholds by scope. Expand an approved range only within the real subnet and after a static-IP inventory and network impact review.

<a id="chapter-14"></a>

## 14. DHCP failover and high availability

![Load balance serves at a configured ratio. Hot standby designates active and standby partners.](DHCP_Failover_v110.png)

### Extended lab · Choose a mode and prepare two servers

Use two separate authorized DHCP member servers in an extended lab, for example DHCP-A and DHCP-B. Give them fixed addresses, working internal DNS, synchronized clocks and bidirectional TCP 647 reachability. Clients or relays must reach both partners. Windows DHCP failover covers DHCPv4 and works with two members per relationship. It shares lease state, while scope configuration changes require replication. A target scope must not already exist independently on the partner.

- **Load balance** splits client service by a configured ratio, often 50/50.
- **Hot standby** designates active and standby roles. A reserved percentage gives standby addresses for new clients in certain interruption states.
- **MCLT** (Maximum Client Lead Time) bounds how far a server may extend a lease beyond what its partner knows. It affects takeover timing. Communication Interrupted and Partner Down have different implications. Never declare Partner Down while an unreachable partner might still be serving clients.

### GUI · Configure a relationship and replicate changes

1. On DHCP-A right-click the eligible scope and choose **Configure Failover**. Select the scope and partner. Review the relationship name, mode, MCLT, reserve/ratio, state transition settings and message authentication. Use a secret obtained from approved storage.
2. Finish and confirm the scope appears on DHCP-B. Compare both views. For later scope changes use **Replicate Scope** from the authoritative side, then verify destination options and reservations.
### Alternative · Create and inspect a relationship in PowerShell

Run these commands on DHCP-A for a disposable VLAN70 scope.

```powershell
$secret = Get-Credential -UserName "FailoverSharedSecret" `
  -Message "Enter the relationship secret in the password field"
Add-DhcpServerv4Failover -Name VLAN70-HA -PartnerServer dhcp-b.lab.example `
  -ScopeId 192.168.70.0 -LoadBalancePercent 50 `
  -SharedSecret ($secret.GetNetworkCredential().Password)
Remove-Variable secret
Get-DhcpServerv4Failover -Name VLAN70-HA
Invoke-DhcpServerv4FailoverReplication -Name VLAN70-HA
```

Replace the partner name with the resolvable extended lab server. The shared secret is passed to the cmdlet as text in memory. Do not persist it in scripts or logs. For hot standby use the hot-standby parameter set and choose the local role with `ServerRole`.

### Practice and check

`Test-NetConnection dhcp-b.lab.example -Port 647` should succeed from DHCP-A. Check state Normal, scopes and lease agreement, then rehearse a controlled single-partner outage on disposable infrastructure. Verify a test client’s renewal and both partners’ return to Normal. If replication fails, check TCP 647, DNS, time, shared secret and state. Plan downtime simulations away from production.

<a id="chapter-15"></a>

## 15. Secure DNS dynamic updates

### Decide who owns the records

An A record maps a name to an IPv4 address. A PTR maps an address to a name. DHCP option 81 (Client Fully Qualified Domain Name (FQDN)) helps the client and server negotiate DNS registration. DHCP option 015 supplies a suffix, which is separate from update permission. A typical Windows client can update its A record while the DHCP server updates PTR, depending on policy and negotiation.

Use AD-integrated zones with **Secure only** updates. If DHCP writes on behalf of clients, use a dedicated standard domain account for updates. A DHCP role on a domain controller can otherwise inherit powerful DNS permissions. Avoid privileged administrator credentials and do not add a domain controller to DnsUpdateProxy as a shortcut. For failover partners that update the same records, configure a common dedicated update identity under the organization’s account policy.

### Extended lab · Configure DNS updates in the GUI

1. In DNS Manager, confirm the relevant forward and reverse zones and secure update setting. In DHCP console review the server/scope **DNS** properties and decide whether the server updates records on request or always, and whether to remove the records it owns when leases are deleted.
2. Under DHCP IPv4 properties, use **Advanced > Credentials**. Supply the dedicated account. Store and rotate it through the approved credential process. These credentials must be configured again after restoring the DHCP database.
### Alternative · Set DNS credentials in Windows PowerShell

Substitute your dedicated identity and run the following on the DHCP server.

```powershell
$credential = Get-Credential -UserName "LAB\svc-dhcp-dns" `
  -Message "Enter the dedicated DNS update credential"
Set-DhcpServerDnsCredential -Credential $credential
Get-DhcpServerDnsCredential
Get-DhcpServerv4DnsSetting
```

On a disposable client renew the lease and query its actual FQDN and reverse address. Verify record ownership and the DHCP/DNS event logs. If A exists and PTR is missing, verify reverse zone, update policy and ownership. Existing records may belong to another updater. Resolve ownership through reviewed DNS administration and keep secure updates enabled. Verify both partners can update the intended records before failover testing.

<a id="chapter-16"></a>

## 16. DHCP backup and restoration

![Native database backup and restoration versus portable XML migration](DHCP_Recovery_v110.png)

### Extended lab · Back up and recover the DHCP database

A native DHCP backup preserves the DHCP database for restoration. A configuration export is a separate portability workflow. In DHCP console, right-click the server and select **Backup**. Choose a restricted local directory accessible to the server. Keep a protected off-host copy and record the source server, date, version and retention. Create folders and permissions before using the following commands.

### Alternative · Back up using Windows PowerShell

```powershell
# On a source DHCP server in the recovery exercise.
Backup-DhcpServer -Path "C:\DHCP-Recovery\Native"
Get-ChildItem "C:\DHCP-Recovery\Native"
```

### Rehearse restore

Restore on a disposable, isolated, compatible DHCP host under a recovery plan. Keep it away from clients served by the original server. In DHCP console right-click the recovery server, select **Restore**, and select the native backup folder. Read any prompts and allow for service interruption. 

### Alternative · Restore using Windows PowerShell

Run on the isolated recovery host.

```powershell
Restore-DhcpServer -Path "C:\DHCP-Recovery\Native"
Get-Service DHCPServer
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.70.0
```

Check scope, leases, options, reservations and exclusions against the pre-backup inventory. Reconfigure DNS update credentials separately, verify authorization and bindings for the actual recovery server and test a disposable client before any cutover. Backup age matters because recently allocated addresses might be absent. If restoration fails, verify backup format, role/version, paths and permissions, then review DHCP events. Do not repeatedly restore over an active live server.

<a id="chapter-17"></a>

## 17. DHCP server migration

### Extended lab · Stage a standalone migration

Use two authorized hosts in an extended lab with separate approved identities and static IPs. Keep the target isolated from serving the same clients while staging. Inventory scopes, leases, options, reservations, policies, relay targets, DNS credentials, bindings and failover relationships. Baseline server and scope options. Save a native backup plus an XML export. For a failover migration use Microsoft’s distinct staged partner procedure, referenced in [Chapter 23](#chapter-23).

```powershell
# Source DHCP host; directory must exist and be protected.
Export-DhcpServer -File "C:\DHCP-Move\dhcp.xml" -Leases
# Target DHCP host; copy XML securely and create the backup directory first.
Import-DhcpServer -File "C:\DHCP-Move\dhcp.xml" `
  -BackupPath "C:\DHCP-Move\BeforeImport" -Leases
```

`Leases` includes lease data on export and imports it on the target. `BackupPath` saves the target’s prior configuration. Start from an empty target or explicitly resolve conflicts after inventory. The GUI helps compare scopes, properties, Address Leases, options and reservations after import. Use the supported cmdlets for the portable XML transfer.

### Cut over and roll back safely

1. Set a change window and an abort point. Prepare server authorization and DNS credentials independently. Rehearse in an isolated copy before production.
2. Quiesce source servicing and obtain the final migration data. Keep the target from serving until source service for that subnet is withdrawn. Change approved relay/helper targets and validate firewall and bindings.
3. Check the role, service, authorized identity, scope states and options. Renew a pilot client, check DNS/SRV, observe lease continuity, and monitor capacity and errors. Confirm the old server no longer responds for the migrated scopes.
4. If validation fails, isolate the target first. Restore approved relay paths and resume source service only after reviewing leases issued during the cutover and resolving duplicate-address risk. Use target pre-import backup when reverting its state.

### Practice and check

Record export time, lease count, target test and rollback timing. Keep a named owner for each cutover and validation action. Treat fresh target leases as live state that needs reconciliation before rollback.

<a id="chapter-18"></a>

## 18. PowerShell administration

### Inventory before changing

Use the DHCP console for orientation, then compare with PowerShell. On DC01 open Windows PowerShell elevated for administrative work. Read-only access can be delegated separately. A remote query can specify `-ComputerName dc01.ad.example.com` where supported. Use approved administration connectivity and verify which server you are querying.

```powershell
$scope = "192.168.50.0"
Get-Service DHCPServer
Get-DhcpServerInDC
Get-DhcpServerv4Scope -ScopeId $scope
Get-DhcpServerv4ScopeStatistics -ScopeId $scope
Get-DhcpServerv4Lease -ScopeId $scope
Get-DhcpServerv4Reservation -ScopeId $scope
Get-DhcpServerv4OptionValue
Get-DhcpServerv4OptionValue -ScopeId $scope
Get-DhcpServerv4Binding
```

Expect the DHCPServer service Running in a functioning lab, a DC01 authorization entry, scope state Active after [Chapter 08](#chapter-08), scope DNS values and no option 003. Lease and reservation counts depend on which exercise you reached. Confirm the relevant lab NIC is enabled for DHCP bindings. Read `Get-Help <Cmdlet> -Full` and check the expected parameter set before write operations. `-WhatIf` is useful where supported, but does not replace verification.

### Practice and check

Compare ScopeId, state and range with the console output. Snapshot the actual configuration and record timestamp, server and change ID. After a scoped change, verify it from the server and through the client’s effective settings.

```text
DC01 · illustrative administrative evidence
Service       DHCPServer                      Running
Authorization dc01.ad.example.com             192.168.50.10
Scope         192.168.50.0  AD-LAB-SCOPE       Active
Options       6  192.168.50.10                 15  ad.example.com
Reservation   192.168.50.150                   CLIENT01
```

Interpret the option rows only after checking the server and scope results individually. Treat a missing 003 as successful only when it is absent from any applicable server, scope or policy setting and the client confirms a blank gateway.

<a id="chapter-19"></a>

## 19. Real-world troubleshooting scenarios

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

<a id="chapter-20"></a>

## 20. Production security and best practices

### Protect the service and monitor it

- Delegate read and change access separately. Restrict administration paths, keep Windows updated and avoid using a domain controller for extra roles by default.
- Apply DHCP snooping on supported managed switches after testing. Trust only appropriate paths toward authorized DHCP servers or relays. Keep access ports untrusted as appropriate. Review device-specific handling of relay information (option 82), trunks and rate limits before rollout.
- Keep AD authorization accurate and monitor for unexpected responders. Authorization does not replace layer-2 defenses.
- In the DHCP console inspect **IPv4 > Properties > General** for audit logging settings. On the server review the configured audit location, commonly under `%SystemRoot%\System32\Dhcp`, and **Event Viewer > Applications and Services Logs > Microsoft > Windows > DHCP-Server**. Review the available administrative and operational channels. Correlate time, scope, adapter and error before changing configuration.
- Monitor free capacity, decline spikes, service health, authorization, DNS update failures, partner state and backup success. Record approved scope ranges, reservations, relay addresses, change owners, dates and tested recovery procedures. Protect copies that contain device identifiers or internal addressing.

### Practice and check

Create a monitoring plan for each DHCP scope covering a capacity threshold, alert recipient and a test of alert delivery. Record a rollback owner for a proposed change. Confirm the plan spans service, directory and network controls without assuming a single control covers every failure.

<a id="chapter-21"></a>

## 21. Final practical lab and validation checklist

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

Use the [Lab Validation Checklist](DHCP_Lab_Validation_Checklist.md) to record date, expected result, actual value and follow-up action. Production deployment requires a separate design and change review.

### Printable validation checklist · DC01 and CLIENT01

Date ____________________     Learner ____________________

- □ **Network** — Both virtual machines are on the same isolated switch. No competing DHCP service is present.
- □ **Server** — DC01 is static at 192.168.50.10/24. DHCP service is Running and DC01 appears in the AD authorization list.
- □ **Scope** — AD-LAB-SCOPE is active. Pool .100–.200, exclusion .190–.200, lease 8 days.
- □ **Options** — 006 is 192.168.50.10, 015 is ad.example.com, and 003 is unset at server and scope level.
- □ **Client** — CLIENT01 shows DHCP Enabled Yes, confirms the expected DNS settings, and has a blank gateway on the lab adapter.
- □ **Reservation** — After confirming .150 is free and renewing locally, CLIENT01 receives 192.168.50.150.
- □ **Directory** — LDAP SRV lookup identifies DC01 and `nltest /dsgetdc:ad.example.com` succeeds.

Actual result / action ____________________  Evidence / retest ____________________

<a id="chapter-22"></a>

## 22. Command reference and glossary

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

<a id="chapter-23"></a>

## 23. Official Microsoft documentation references

Reviewed 8 December 2026. Windows examples and topology figures are simplified illustrations. Output expectations are documentation-based and intended for the learner to compare with their own VM results.

- [Install, authorize and configure Windows Server DHCP](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server)
- [Windows DHCP PowerShell deployment](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-deploy-wps)
- [DHCP scopes and address planning](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-scopes)
- [Windows client network settings](https://support.microsoft.com/en-gb/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows)
- [DHCP messages and lease troubleshooting](https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-dhcp-issue)
- [DHCP troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/troubleshoot-dhcp-guidance)
- [DHCP server troubleshooting and audit logs](https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-problems-on-dhcp-server)
- [DHCP Server events](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-server-events)
- [DHCP relay agent](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-deploy-relay-agent)
- [DHCP failover architecture](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-failover)
- [Manage DHCP failover relationships](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/manage-dhcp-failover-relationships)
- [Replicate failover scope configuration](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/replicate-dhcp-failover)
- [Secure DNS dynamic updates and credentials](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update)
- [DC Locator and DNS records](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Internal DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Windows Server 2025 DHCP PowerShell module](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/?view=windowsserver2025-ps)
- [Backup-DhcpServer](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/backup-dhcpserver?view=windowsserver2025-ps)
- [Restore-DhcpServer](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/restore-dhcpserver?view=windowsserver2025-ps)
- [Export-DhcpServer](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/export-dhcpserver?view=windowsserver2025-ps)
- [Import-DhcpServer](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/import-dhcpserver?view=windowsserver2025-ps)
- [Migrate a DHCP failover deployment](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/migrate-existing-dhcp-failover)
- [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)
