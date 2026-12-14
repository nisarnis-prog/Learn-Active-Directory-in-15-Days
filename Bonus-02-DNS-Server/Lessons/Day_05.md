# Day 05 · Installing DNS Server on Windows Server 2025

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

[Before You Begin](../Labs/Setup.md) · [Check your answer](../Resources/Answers.md)

## Installing DNS Server on Windows Server 2025

> Goal • Prepare stable addresses, install the role and distinguish a listening server from one that knows your zone.

### Required • set the practice adapters

Begin with the isolated guests from the topology page. Confirm their computer names with hostname in PowerShell. Use the VM console so changing an address cannot disconnect your session. Record the original automatic or manual settings first.

1. On DNS01 press Windows+R, type ncpa.cpl and press Enter. Right-click the connected practice adapter > Properties. Select Internet Protocol Version 4 (TCP/IPv4) > Properties.

2. Select Use the following IP address. Enter the DNS01 row below. Select Use the following DNS server addresses. Enter Preferred DNS server. Leave gateway and alternate DNS blank. Select OK > Close.

**Illustration · IPv4 Properties · DNS01**

| Selection | Value |
|---|---|
| IP address | 192.168.50.30 |
| Subnet mask | 255.255.255.0 |
| Preferred DNS server | 192.168.50.30 |

3. Repeat on the other two guests with their own rows. Leave IPv6 enabled. Do not borrow DC01’s address. Each DNS server will resolve locally after installation.

| Guest | IPv4 address | Preferred DNS |
|---|---|---|
| DNS01 | 192.168.50.30 | 192.168.50.30 |
| DNS02 | 192.168.50.31 | 192.168.50.31 |
| TEST01 | 192.168.50.50 | 192.168.50.30 |

```powershell
ipconfig /all
```

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

Check the active adapter. The second command filters DNS server lists to IPv4. A 169.254 address usually indicates automatic addressing without a lease. Reopen the correct adapter. Name queries may fail before the role exists.

> Undo • Restore the values you recorded, including both automatic options if originally selected. Never apply these rows to CLIENT01.

## Install the role and open DNS Manager

> Required • DNS01 now, DNS02 before Day 07. Start with the static server from the previous page. Use an administrator account. Do not reinstall DNS on DC01.

1. Open Start > Server Manager > Manage > Add Roles and Features. On Before You Begin choose Next. Choose Role-based or feature-based installation > Next.

2. Select a server from the server pool. Highlight the local name and verify its IP. Select Next. On Server Roles tick DNS Server. Keep Include management tools selected and click Add Features.

**Illustration · Add Roles and Features Wizard**

| Selection | Value |
|---|---|
| Destination server | DNS01 · 192.168.50.30 |
| Server Roles | DNS Server selected |
| Features | Keep required tools |

3. Select Next through Features and the DNS Server information page. Review Confirmation > Install. Wait for success, then Close. If warned about dynamic addressing, stop and verify the active adapter first.

### PowerShell alternative • choose one method

Open Start, search Windows PowerShell, right-click > Run as administrator > Yes. Type each command on one line. The first installs the DNS role and console. Skip it after GUI installation. The last two checks apply to either route.

```powershell
Install-WindowsFeature -Name DNS -IncludeManagementTools
```

```powershell
Get-WindowsFeature -Name DNS
```

```powershell
Get-Service -Name DNS
```

Expect Installed and Running respectively. A role can be installed while its service is stopped. Inspect Event Viewer on Day 09 if startup fails.

4. Open Server Manager > Tools > DNS or Windows+R > dnsmgmt.msc. Expand DNS01. Forward Lookup Zones holds names, Reverse Lookup Zones holds pointers and Conditional Forwarders holds routing rules. Select a folder to see its contents on the right.

> Check 05 — Why might the service run but fs01 still fail? Keep the role for Day 06. To undo on a disposable guest after preserving data, use Manage > Remove Roles and Features, select that server, clear DNS Server and confirm removal.
