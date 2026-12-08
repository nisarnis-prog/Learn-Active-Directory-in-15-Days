# Troubleshooting Guide

Prepared by Nisar Muhammad

## First observations

Reproduce only inside the isolated lab. Record the affected VM, time, account, exact error, recent changes and last known good state. Test one layer at a time: operating system and adapter, local IP and subnet, DNS, controller discovery, credentials and permissions. Preserve the firewall and other security controls. Changes to production require authorization and a rollback plan.

## Virtualization unavailable

- Symptoms and causes: VM start fails, Hyper-V is missing or Task Manager shows virtualization disabled. Causes include firmware settings, unsupported Windows edition or missing processor features.
- Diagnose and resolve: Confirm host edition, processor support and virtualization status. On an authorized host, follow its vendor documentation to enable hardware virtualization. If the host is itself a VM, check whether the supported platform exposes nested virtualization.
- Verify: Reboot if needed and start a VM. Confirm the host now reports enabled and the guest boots normally.

## Insufficient RAM or disk

- Symptoms and causes: VM pauses, setup stops or updates fail because startup RAM, the guest disk or the host storage is exhausted.
- Diagnose and resolve: Measure host memory and disk and check guest allocation. Stop other VMs safely, free host capacity and allocate at least the course sizes. Expand virtual disk and guest partition only through supported procedures, with a backup first.
- Verify: Boot both guests and check available free space before patching.

## Windows installation fails

- Symptoms and causes: A boot loop, no boot media or an edition without a graphical desktop. Typical causes are unattached or corrupt ISO, wrong boot order, or installing Server Core.
- Diagnose and resolve: Confirm official media, matching architecture, UEFI boot order and available virtual disk. Boot the ISO, verify Desktop Experience is selected on the server, and eject the ISO after installation. Do not reinstall onto a disk that might contain other data.
- Verify: Sign in through the VM console and confirm the server edition and desktop.

## Windows 11 TPM or Secure Boot check fails

- Symptoms and causes: Setup reports unsupported hardware. The VM may lack UEFI, enabled Secure Boot, a virtual TPM 2.0 or minimum CPU, RAM or disk allocation.
- Diagnose and resolve: Check the machine generation and security configuration against Microsoft or the Oracle manual. Enable the supported settings or rebuild only the empty VM with the appropriate generation. When encryption is enabled, retain recovery information before changing security hardware.
- Verify: Windows Setup accepts the VM. After installation check `msinfo32` and `tpm.msc` for the expected mode and TPM.

## VM network connectivity

- Symptoms and causes: Hosts cannot contact each other. Adapters might use different switches, a disconnected virtual cable or a leftover temporary NAT adapter.
- Diagnose and resolve: Compare hypervisor network names and NIC state, then run `ipconfig /all` in both VMs. Attach only the intended lab adapter to the same private/internal network. An ICMP timeout can be a firewall behavior.
- Verify: Use a DNS query to DC01 once DNS is installed. Before installation, verify guest configuration and switch membership from the console.

## Incorrect static IPv4

- Symptoms and causes: A self-assigned 169.254.x.x address, address conflict, wrong mask or wrong adapter.
- Diagnose and resolve: In `ncpa.cpl` identify the lab adapter and set the course addresses and 255.255.255.0 mask. Leave its gateway blank. Do not change the physical host's adapter.
- Verify: Run `ipconfig /all` in each guest and compare to the lab table.

## DNS resolution fails

- Symptoms and causes: nslookup returns a timeout or name error. DNS might point to a public server, the lab zone may be absent or the DNS service may be unavailable.
- Diagnose and resolve: Compare the default resolver with a direct lookup against 192.168.50.10. On DC01 confirm the DNS Server service and zone in DNS Manager. Correct adapter DNS and zone errors before clearing client caches.
- Verify: Query ad.example.com and check the authoritative lab answer.

## Missing AD DNS SRV records

- Symptoms and causes: A domain A lookup works but the SRV lookup returns no controller. The AD zone might be unhealthy or records may have failed to register.
- Diagnose and resolve: Query the exact _ldap._tcp.dc._msdcs record, confirm DC01's preferred DNS, inspect DNS Manager and Event Viewer, and run an authorized controller DNS diagnostic. Correct service or zone health and follow Microsoft's registration guidance. Do not invent records to hide an underlying health problem.
- Verify: Repeat the SRV lookup and use nltest to check discovery.

## Controller discovery failure

- Symptoms and causes: nltest reports no DC or returns the wrong target. Check incorrect DNS, unreachable controller, or unhealthy AD services.
- Diagnose and resolve: Test IP and DNS layers, then SRV records. Check DC01's service state and `dcdiag` as an authorized admin. Resolve service and routing issues before trying domain join again.
- Verify: `nltest /dsgetdc:ad.example.com` locates DC01.

## Domain join fails

- Symptoms and causes: Domain not found, access denied or computer account reuse blocked. Potential causes include DNS, time, edition or stale computer object rights.
- Diagnose and resolve: Confirm Windows 11 Pro, exact DNS domain, discoverable DC01 and approved join credentials. Review the domain join log under Windows' debug folder and follow Microsoft guidance for computer account reuse. Do not delete an existing object without determining ownership and impact.
- Verify: Restart after a successful join. Inspect Computer Name and sign in as the HR user.

## Incorrect domain credentials

- Symptoms and causes: The account or password is rejected. You may be at a local prompt, typing the wrong prefix or using a password that has changed.
- Diagnose and resolve: On Other user check the keyboard layout and domain-qualified username or UPN. Verify the account status on DC01 through authorized support and use the approved recovery process if necessary.
- Verify: Sign in with the intended domain account and run `whoami`.

## Time synchronization and Kerberos

- Symptoms and causes: Authentication fails despite correct DNS. Kerberos, the Windows domain authentication protocol, is sensitive to clock skew. Host, guest and domain time sources may differ.
- Diagnose and resolve: Check actual UTC time, time zone and `w32tm /query /status`. Correct the legitimate time source for the domain and check that the client follows the domain hierarchy after joining. Avoid changing system time indiscriminately or loosening Kerberos policy.
- Verify: Compare time again and retry a fresh domain sign-in.

## User sign-in fails

- Symptoms and causes: First sign-in cannot contact the controller, password change is needed or an offline cached session behaves differently.
- Diagnose and resolve: Check Other user and domain context, controller discovery, time and account status. Confirm DC01 is online for the first sign-in or password change. Review relevant event logs before resetting the account.
- Verify: Reconnect, sign in and test a resource that needs live authorization.

## Account locked or disabled

- Symptoms and causes: An error indicates lockout or disabled status. Repeated lockouts can come from stored passwords or background tasks.
- Diagnose and resolve: Verify identity and authorization first. In ADUC inspect the Account tab and relevant permitted logs. Address repeated stale credentials before unlocking. Enable a disabled account only with approval.
- Verify: Confirm the expected account state, then sign in and check whether the issue recurs.

## Group membership not refreshed

- Symptoms and causes: ADUC shows the user in the group but access or whoami does not reflect membership in the existing session.
- Diagnose and resolve: Confirm spelling and membership within the proper domain, then sign out and sign in. If needed, close existing share connections by signing out before testing again.
- Verify: `whoami /groups` shows the intended group in the fresh session.

## Shared folder access denied

- Symptoms and causes: The share opens for administrators but not the expected department user. Membership, share permissions or NTFS permissions can cause denial.
- Diagnose and resolve: Check the exact UNC path (a Windows network path), active identity, fresh token, share permission and NTFS Effective Access. Correct the intended group or permission layer and keep administrators' access.
- Verify: Try the permitted share and a separate share that should remain denied.

## Incorrect inherited permissions

- Symptoms and causes: A user has access unexpectedly, or an entire subtree loses access after a change. Permissions may have propagated from a parent.
- Diagnose and resolve: Identify the inherited source in Security → Advanced. Compare before and after. Correct the narrowest applicable scope and preserve SYSTEM and administrator entries. Record and back up the prior permission state before changes.
- Verify: Review inheritance and run both permitted and denied standard-user tests.

## Group Policy not applying

- Symptoms and causes: The policy is missing from applied user settings, or the UI remains available. Possible causes include the wrong OU, disabled or missing link, filtering, stale session, conflicts or loss of DC connectivity.
- Diagnose and resolve: Confirm the HR user's OU, link and user policy status. In the affected session run gpupdate and gpresult. Use the GroupPolicy Operational log in Event Viewer to inspect errors. Check DNS and DC connectivity before changing any filtering.
- Verify: Confirm the GPO under applied user policies and check Control Panel or Settings. Verify a user outside HR is outside the demonstration policy's scope.

## Official documentation

Reference links reviewed 2026-12-08.

- [Hyper-V hardware requirements](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/host-hardware-requirements)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Oracle VirtualBox User Guide](https://download.virtualbox.org/virtualbox/7.2.8/UserManual.pdf)
- [Install Windows Server from installation media](https://learn.microsoft.com/en-us/windows-server/get-started/install-windows-server)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Troubleshoot domain join failures](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)
- [Netjoin domain join hardening and account reuse](https://support.microsoft.com/en-us/topic/kb5020276-netjoin-domain-join-hardening-changes-2b65a0f3-1f4c-42ef-ac0f-1caaf421baf8)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [Account lockout event reference](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4740)
- [Windows access control overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control)
- [Windows SMB overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)

[Course roadmap](../README.md#15-day-roadmap)
