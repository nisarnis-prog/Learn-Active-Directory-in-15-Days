# Command Reference

Prepared by Nisar Muhammad

## Running the commands

Open Start → Command Prompt. Use a regular console unless marked elevated. For elevation, right-click Command Prompt → Run as administrator, then authorize the prompt. Commands have illustrative expectations below, not captured lab output. Run user checks in the affected user's own session.

## Identity and connection

- `hostname` — Both VMs, regular. Expect DC01 on the server and CLIENT01 on the client.
- `whoami` — Both, regular. In the Day 11 client session expect a domain-qualified name such as ad\hr.user.
- `whoami /groups` — Both, regular. On CLIENT01 after Day 12, expect the relevant departmental group after a fresh sign-in.
- `ipconfig /all` — Both, regular. Check expected hostname, adapter, address, mask, DNS and absence of a default gateway on the lab interface.
- `ipconfig /flushdns` — Both, elevated. Clears the local DNS resolver cache. Verify by querying the configured resolver again. It does not repair a missing DNS server record.
- `ping 192.168.50.10` — CLIENT01, regular. Replies show IPv4 reachability if ICMP echo is permitted. A timeout can also mean the firewall blocks echo. Do not infer that all services are down.

## DNS and controller discovery

- `nslookup ad.example.com` — CLIENT01, regular. In this lab expect the domain A answer to include 192.168.50.10.
- `nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com` — CLIENT01, regular. Expect a service answer identifying dc01.ad.example.com. This checks the locator record, not successful authentication.
- `nltest /dsgetdc:ad.example.com` — CLIENT01 or DC01, run from an authorized elevated console for consistent access. Expect DC01 and the AD domain information. Use it after verifying DNS.
- `dcdiag` — DC01, elevated with appropriate directory permissions. Reviews controller health. Inspect failing tests in context rather than assuming all connectivity problems have the same cause. External name resolution is outside this isolated lab.
- `w32tm /query /status` — Both VMs, use an authorized elevated console. Compare the reported time source and synchronization status with actual clock readings on both machines.

## Policy

- `gpupdate /force` — CLIENT01. Run in the affected user's session for user policy. Use an authorized administrative session when needed for computer-scope diagnosis. Expect a refresh or guidance to sign out or restart.
- `gpresult /r` — CLIENT01, run in the affected user's session to inspect applied user GPOs. Use elevation with suitable credentials for computer results. A non-elevated user may only see the user scope. Look for HR - Restrict Control Panel under applied user GPOs for the HR test.

## Administrative shortcuts

- `sysdm.cpl` — Both, opens System Properties. Viewing is generally available to a standard user. Changes to name or membership need appropriate administrator rights.
- `ncpa.cpl` — Both, opens Network Connections. View adapter state, use administrative rights to modify IPv4 properties.
- `dsa.msc` — DC01, opens Active Directory Users and Computers after tools are installed. Operation permissions follow directory delegation.
- `dnsmgmt.msc` — DC01, opens DNS Manager after tools are installed. Modifying DNS requires authorized DNS rights.
- `gpmc.msc` — DC01, opens Group Policy Management when installed. Creating, editing and linking require the respective delegated rights.
- `eventvwr.msc` — Both, opens Event Viewer. Standard access varies by log. Use delegated access or elevation for restricted logs such as Security.

## Official documentation

Reference links reviewed 2026-12-08.

- [Windows command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [dcdiag command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [gpupdate command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate)
- [gpresult command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)

[Course roadmap](../README.md#15-day-roadmap)
