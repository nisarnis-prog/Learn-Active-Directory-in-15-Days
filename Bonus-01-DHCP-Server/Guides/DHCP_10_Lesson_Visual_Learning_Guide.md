# Learn DHCP Server — 10-Lesson Visual Learning Guide

**Complete Beginner's Guide · From Zero Knowledge to Hands-on Practice**

Prepared by **Nisar Muhammad** · [@nisarmohammed](https://www.instagram.com/nisarmohammed/)

Study all 10 lessons by scrolling down this single page. Each lesson combines the original approved poster, concept, practical instructions, verification and a knowledge check. The 23-chapter DHCP guide remains the full technical reference.

**Lab safety:** Use only a private/isolated authorized network; never connect a training DHCP server to production. Procedures and sample results were documentation-reviewed, not independently executed in a live lab.

**Lab continuity:** DC01 is Windows Server 2025 with AD DS/DNS at `192.168.50.10`; CLIENT01 is Windows 11 Pro, initially static at `192.168.50.20`. Both use isolated `192.168.50.0/24`, domain `ad.example.com` and no gateway. [Complete the AD lab first](../../Guides/Active_Directory_15_Days_Complete_Beginners_Guide.md).

## Jump to a lesson

- [Lesson 01 — What is DHCP?](#lesson-01)
- [Lesson 02 — Static IP vs Dynamic IP](#lesson-02)
- [Lesson 03 — How DHCP Works (DORA)](#lesson-03)
- [Lesson 04 — Install DHCP Server](#lesson-04)
- [Lesson 05 — Authorize DHCP in Active Directory](#lesson-05)
- [Lesson 06 — Create Your First DHCP Scope](#lesson-06)
- [Lesson 07 — Configure DHCP Scope Options](#lesson-07)
- [Lesson 08 — Configure and Test Your Client](#lesson-08)
- [Lesson 09 — DHCP Reservations and Management](#lesson-09)
- [Lesson 10 — DHCP Troubleshooting](#lesson-10)

---

<a id="lesson-01"></a>

## Lesson 01 — What is DHCP?

[![Lesson 01 poster](../Posters/Lesson_01_What_Is_DHCP.png)](../Posters/Lesson_01_What_Is_DHCP.png)

### Learning objective

Explain what a DHCP lease provides and why centralized addressing matters.

### Learn what a lease provides

Dynamic Host Configuration Protocol (DHCP) gives a device an Internet Protocol version 4 (IPv4) address, subnet mask and lease duration. It can also send configuration such as DNS servers, a DNS suffix and a default gateway. A lease is a time-limited allocation. The server tracks which addresses it has issued so it can allocate other addresses to other clients.

In a small office, static addressing means entering settings separately on every computer. A DHCP server centralizes address allocation and common settings. A router forwards traffic between networks, Domain Name System (DNS) resolves names, and Active Directory authenticates users and computers. DHCP supplies settings those services may depend on.

### Expected results and verification

List the settings a PC needs to reach another device on the same subnet. In this lab it needs an address and mask for local IP communication, plus internal DNS to locate AD services by name. The lab has no gateway. Verify that you can distinguish a DHCP server, a DNS server and a router even when several roles share a machine.

### Knowledge check

Which settings can DHCP supply? How is it different from DNS?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-02"></a>

## Lesson 02 — Static IP vs Dynamic IP

[![Lesson 02 poster](../Posters/Lesson_02_Static_IP_vs_Dynamic_IP.png)](../Posters/Lesson_02_Static_IP_vs_Dynamic_IP.png)

### Learning objective

Distinguish static addresses, dynamic leases and reservations.

### Choose the appropriate address assignment

A manually configured static address stays in place until an administrator changes it. A dynamically assigned address is issued for a lease period and may change. A reservation also uses DHCP, but ties an address to a specific client identifier. Windows clients commonly use the adapter Media Access Control (MAC) address as the basis for that identifier.

- DC01 retains static IPv4 192.168.50.10, mask 255.255.255.0 and DNS 192.168.50.10 throughout.
- CLIENT01 starts static at 192.168.50.20 with the same mask and DNS. Switch only its lab adapter to automatic IP and DNS in [Chapter 09](DHCP_Server_Complete_Beginners_Guide.md#chapter-09).
- The pool starts at 192.168.50.100, so neither initial static address overlaps it. Keep a record of all static assignments outside the pool or explicitly excluded.

### Expected results and verification

On each VM, run `ipconfig /all`. Locate the active adapter, DHCP Enabled, IPv4, mask and DNS. Both initially show DHCP Enabled No on the relevant adapter. A different active adapter or multiple virtual NICs can make the first displayed address misleading. Identify interfaces by adapter name and virtual switch before changing settings.

### Knowledge check

Why must the static DC01 address remain outside the DHCP pool?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-03"></a>

## Lesson 03 — How DHCP Works (DORA)

[![Lesson 03 poster](../Posters/Lesson_03_How_DHCP_Works.png)](../Posters/Lesson_03_How_DHCP_Works.png)

### Learning objective

Understand Discover, Offer, Request and Acknowledge, including UDP ports.

### Follow a new lease

DORA stands for Discover, Offer, Request and Acknowledge (ACK).

The client listens on User Datagram Protocol (UDP) port 68. The server listens on UDP 67. A client without an address initially broadcasts Discover on its local network. Offer and ACK delivery can vary with client state, flags and relay behavior. The initial Request selects an offer and informs other responding servers which offer was accepted.

- **Discover** looks for servers. **Offer** proposes an address and settings.
- **Request** selects a lease, verifies a previous address or renews a current lease, depending on client state.
- **ACK** confirms the lease or acknowledges an Inform with settings. **NAK** rejects invalid address use and can cause the client to restart acquisition.
- **Decline** reports a detected address conflict. **Release** relinquishes the lease. **Inform** asks for options when the client already has an address and does not need a lease.

### Expected results and verification

Trace who sends each message. If a supported capture facility is available in the isolated lab, start a local capture before [Chapter 09](DHCP_Server_Complete_Beginners_Guide.md#chapter-09) and observe DHCP traffic only on the lab adapter. Request plus ACK without Discover can be normal during renewal. If Discover has no Offer, check the switch, relay where applicable, server state and scope capacity before changing the client.

### Knowledge check

Can you name DORA in order and identify UDP ports 67 and 68?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-04"></a>

## Lesson 04 — Install DHCP Server

[![Lesson 04 poster](../Posters/Lesson_04_Install_DHCP_Server.png)](../Posters/Lesson_04_Install_DHCP_Server.png)

### Learning objective

Install the DHCP Server role on the isolated Windows Server 2025 lab.

### GUI · Add the role on DC01

Verify the static address and use an account allowed to install roles. In **Server Manager > Manage > Add Roles and Features**, proceed past the welcome screen, choose **Role-based or feature-based installation**, select DC01, check **DHCP Server**, and choose **Add Features** for the management tools. Accept the needed defaults, review the confirmation, select **Install**, verify success and close. Continue with post-install configuration in [Chapter 06](DHCP_Server_Complete_Beginners_Guide.md#chapter-06).

### Alternative · Install using Windows PowerShell

Use one installation method. Run the following commands on DC01.

```powershell
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Get-WindowsFeature -Name DHCP
Get-Service DHCPServer
```

`-Name DHCP` selects the role and `-IncludeManagementTools` adds the console and management components. Expect Installed for the feature. Inspect service state separately. Installation success does not establish AD authorization or an active scope.

### Expected results and verification

Save the feature and service results. Confirm DHCP appears under Server Manager Tools. If installation fails, record the result and review Server Manager and Windows servicing events, available disk and pending servicing operations before retrying. Verify DC01 still has 192.168.50.10 and no gateway.

### Knowledge check

Does installing the role automatically authorize the server or activate a scope?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-05"></a>

## Lesson 05 — Authorize DHCP in Active Directory

[![Lesson 05 poster](../Posters/Lesson_05_Authorize_DHCP_In_Active_Directory.png)](../Posters/Lesson_05_Authorize_DHCP_In_Active_Directory.png)

### Learning objective

Authorize the DHCP server in AD and verify authorization.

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

### Expected results and verification

Expect an authorized entry containing 192.168.50.10 and dc01.ad.example.com, with the service available for leasing after scope activation. If the entry is absent, verify permissions, the name/IP pair, AD DNS and replication. If the entry exists but the service reports unauthorized, examine DHCP Server events and verify access to AD. Do not remove directory entries without confirming ownership. AD authorization limits participating Windows DHCP servers. Switch-level controls are needed to mitigate other rogue DHCP devices.

### Knowledge check

What confirms DC01 is listed as an authorized DHCP server?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-06"></a>

## Lesson 06 — Create Your First DHCP Scope

[![Lesson 06 poster](../Posters/Lesson_06_Create_Your_First_DHCP_Scope.png)](../Posters/Lesson_06_Create_Your_First_DHCP_Scope.png)

### Learning objective

Create an inactive IPv4 scope with a correct pool and exclusions.

### GUI · Build the inactive scope

A scope represents one IPv4 subnet with an allocation range, exclusions, lease settings and options. DC01 must be authorized and retain its static address outside the pool.

1. In `dhcpmgmt.msc`, expand DC01, right-click **IPv4**, and select **New Scope**.
2. Enter AD-LAB-SCOPE. Set start 192.168.50.100, end 192.168.50.200 and mask 255.255.255.0.
3. Add the inclusive exclusion 192.168.50.190–192.168.50.200. Set the lease to 8 days.
4. Choose to configure options later and finish with the scope inactive. [Chapter 08](DHCP_Server_Complete_Beginners_Guide.md#chapter-08) sets options and activates it.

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

### Expected results and verification

Verify State Inactive, the 8-day duration and the exact exclusion. If the wizard rejects the range, derive the /24 network address and check for a duplicate or overlapping scope. Keep CLIENT01 static until the next two chapters.

### Knowledge check

How many addresses remain after the exclusion range? Is the scope inactive?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-07"></a>

## Lesson 07 — Configure DHCP Scope Options

[![Lesson 07 poster](../Posters/Lesson_07_Configure_DHCP_Scope_Options.png)](../Posters/Lesson_07_Configure_DHCP_Scope_Options.png)

### Learning objective

Configure internal DNS, verify option inheritance and activate the scope.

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

### Expected results and verification

Verify scope State Active, options 006 and 015 as specified, and no 003 at either level. Later check CLIENT01’s actual DHCP-supplied gateway and DNS. An unexpected gateway can also come from another adapter or another DHCP server. Trace its source before making changes.

### Knowledge check

Why must domain clients use internal DNS? Why is there no gateway in this lab?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-08"></a>

## Lesson 08 — Configure and Test Your Client

[![Lesson 08 poster](../Posters/Lesson_08_Configure_And_Test_Your_Client.png)](../Posters/Lesson_08_Configure_And_Test_Your_Client.png)

### Learning objective

Enable automatic addressing on CLIENT01 and validate its lease.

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

Expect DHCP Enabled Yes, an available pool address such as 192.168.50.100, a 255.255.255.0 mask, DHCP and DNS server 192.168.50.10, suffix ad.example.com and a blank gateway on the lab adapter. Windows membership is unchanged. In the DHCP console on DC01 open **AD-LAB-SCOPE > Address Leases** and match the client address and identifier. Verify AD SRV records and DC Locator as in [Chapter 04](DHCP_Server_Complete_Beginners_Guide.md#chapter-04).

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

### Knowledge check

Which ipconfig fields prove CLIENT01 received the correct lease and DNS?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-09"></a>

## Lesson 09 — DHCP Reservations and Management

[![Lesson 09 poster](../Posters/Lesson_09_DHCP_Reservations_And_Management.png)](../Posters/Lesson_09_DHCP_Reservations_And_Management.png)

### Learning objective

Create a reservation safely and verify the actual client lease.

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

### Expected results and verification

Capture the reservation and lease result separately. Expect .150, unchanged DNS, no gateway and no identity mismatch. A reservation entry alone does not prove the client actually obtained that address.

### Knowledge check

How do you confirm the reservation uses the correct client ID and assigned address?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

<a id="lesson-10"></a>

## Lesson 10 — DHCP Troubleshooting

[![Lesson 10 poster](../Posters/Lesson_10_DHCP_Troubleshooting.png)](../Posters/Lesson_10_DHCP_Troubleshooting.png)

### Learning objective

Diagnose lease failures, service problems, AD authorization and DNS settings.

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

For the full set of 16 scenarios (including failover, relay, DNS records and migrations), see [advanced troubleshooting](DHCP_Server_Complete_Beginners_Guide.md#chapter-19).

### Knowledge check

Which read-only checks diagnose an APIPA address, exhausted scope or incorrect DNS?

[Back to lesson index](#jump-to-a-lesson) · [Read the full technical guide](DHCP_Server_Complete_Beginners_Guide.md)

---

## Continue learning

For DHCP relay, multiple VLANs, failover, advanced secure DNS updates, backup/restore, migration and all 16 troubleshooting cases, consult the detailed reference.

- [Complete 23-chapter technical guide](DHCP_Server_Complete_Beginners_Guide.md)
- [Read PDF guide](DHCP_Server_Complete_Beginners_Guide.pdf)
- [PowerShell command reference](DHCP_Command_Reference.md)
- [Lab validation checklist](DHCP_Lab_Validation_Checklist.md)
- [Active Directory visual learning course](../../Guides/Active_Directory_15_Days_Complete_Beginners_Guide.md)
- [Return to main learning portal](../../README.md)

## Final course reminder

[![DHCP guide CTA](../Posters/Lesson_11_CTA_DHCP.png)](../Posters/Lesson_11_CTA_DHCP.png)

Review the parent repository [license](../../LICENSE), [safety notes](../../SAFETY.md) and [disclaimer](../../DISCLAIMER.md).
