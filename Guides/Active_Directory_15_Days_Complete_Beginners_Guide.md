# Learn Active Directory in 15 Days

Complete Beginner's Guide · v1.0.0

Prepared by Nisar Muhammad · [@nisarmohammed](https://www.instagram.com/nisarmohammed/)

This course guides first-time learners through one Windows Server 2025 and Windows 11 Pro lab. Learn one concept, apply it inside your isolated practice environment, and verify the result before continuing. The lab uses the reserved documentation domain ad.example.com. Windows illustrations are simplified teaching diagrams. Examples show expected results rather than records of a live lab run.

Use only systems you own or are authorized to administer. Do not attach the lab to a production network or forward directory or file-service ports. Use fictional data, strong unique credentials, a separate recovery-secret store and documented rollback steps. The license applies only to original educational materials. The guide is educational and supplied as is, without warranty, to the extent permitted by law.

[Safety](../SAFETY.md) · [Disclaimer](../DISCLAIMER.md) · [License](../LICENSE)

## Contents

- [Day 01 — What is Active Directory?](#day-01--what-is-active-directory)
- [Day 02 — Workgroup vs Domain](#day-02--workgroup-vs-domain)
- [Day 03 — What is a Domain Controller?](#day-03--what-is-a-domain-controller)
- [Day 04 — Build Your Own AD Lab](#day-04--build-your-own-ad-lab)
- [Day 05 — Install Windows Server](#day-05--install-windows-server)
- [Day 06 — Install Active Directory](#day-06--install-active-directory)
- [Day 07 — Understanding DNS](#day-07--understanding-dns)
- [Day 08 — Active Directory Structure](#day-08--active-directory-structure)
- [Day 09 — Create Your First OU](#day-09--create-your-first-ou)
- [Day 10 — Create Your First AD User](#day-10--create-your-first-ad-user)
- [Day 11 — Join a Computer to the Domain](#day-11--join-a-computer-to-the-domain)
- [Day 12 — Active Directory Groups](#day-12--active-directory-groups)
- [Day 13 — Shared Folder Permissions](#day-13--shared-folder-permissions)
- [Day 14 — Create Your First Group Policy](#day-14--create-your-first-group-policy)
- [Day 15 — Daily AD Administration](#day-15--daily-ad-administration)

## Day 01 — What is Active Directory?

![Approved daily poster](../Posters/Day_01_What_Is_Active_Directory.png)

### Learning objectives

Explain why a company needs a directory, distinguish authentication from authorization, and name what administrators manage centrally.

### Prerequisites

None. A Windows computer is helpful for observation. No installation or account changes are required.

### Concept and example

Active Directory Domain Services (AD DS) is Microsoft's directory service for managing users, computers and related information in a Windows domain. A domain is an administrative area with centrally managed accounts. Imagine Demo Company has employees in HR, Finance and IT. Its support team can create one account for a new employee and manage where that account has access. The employee's account is independent of the desk they use.
Authentication checks who is signing in. Authorization decides what that identity may do. A successful sign-in does not grant access to every shared file. Users, computers and groups are directory objects. Group Policy can apply supported settings to users and computers under central administration.

### Implementation walkthrough

1. Identify a person, a Windows computer and a shared resource in the poster. Trace the difference between recognizing the person and deciding whether they may open the resource.
2. On a Windows computer you are authorized to use, open Start → Settings → Accounts → Your info to observe the currently signed-in account. On a fresh Windows installation this might be a local or Microsoft account.
3. Open Start, search for Command Prompt, and run `whoami`. Read the part before and after the backslash. It shows the current security context. Interpret it alongside the domain membership check on Day 02.

### Expected results and verification

Explain in one sentence why a helpdesk could create a user centrally yet still restrict access to the Finance share. Confirm that your Windows identity observation changed no settings.

### Common mistakes and troubleshooting

A folder, a user account and a PC are different resources. Do not infer AD membership from a work email address, or from the display name shown in Settings. If your display name differs from the command output, compare the sign-in context and the account name separately.

### Practical exercise

Draw the three people and resources in Demo Company. Mark where a password reset would be handled and who should approve access to an HR folder.

### Chapter completion checklist

- [ ] I can explain AD DS, authentication and authorization.
- [ ] I can identify a user object and a computer object.

### Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Windows authentication and account stores](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/credentials-processes-in-windows-authentication)

## Day 02 — Workgroup vs Domain

![Approved daily poster](../Posters/Day_02_Workgroup_vs_Domain.png)

### Learning objectives

Compare local accounts with domain accounts and inspect Windows membership without changing it.

### Prerequisites

Day 01 and access to a Windows computer you may inspect. No administrator privileges are needed for the observation.

### Concept and example

A workgroup is a simple arrangement in which each PC manages its own local accounts. Creating the same name on two PCs still creates two identities. In a domain, Windows can use a centrally managed domain account on authorized computers. Domain-joined computers still support local accounts. A domain does not automatically make every computer or share accessible.
Demo Company could keep a local account for servicing a single PC. It uses a domain account for an HR employee who needs approved resources from several managed PCs.

### Implementation walkthrough

1. Press Win + R, enter `sysdm.cpl`, and select OK. The System Properties window opens.
2. Open the Computer Name tab. Locate Full computer name and the Workgroup or Domain value. Write down the category for this exercise without copying organizational names into public notes.
3. Open Command Prompt and run `whoami`. Compare the current sign-in identity with the membership status. Close System Properties without selecting Change.

### Expected results and verification

A new standalone lab PC typically shows a workgroup. A joined computer shows a domain even when a local user is signed in. Confirm you can distinguish membership from the account currently in use.

### Common mistakes and troubleshooting

A computer name identifies a computer. A workgroup label does not create a centrally managed account. If the Run dialog is unavailable, search Windows for `sysdm.cpl` or try Settings → System → About for a read-only overview. Managed devices may hide membership controls.

### Practical exercise

Explain how a password change for an employee would be handled on two workgroup PCs with separate accounts and on two domain-joined PCs using one domain identity.

### Chapter completion checklist

- [ ] I observed the Computer Name tab without changing membership.
- [ ] I can describe why identical local usernames can be different identities.

### Official documentation

Reference links reviewed 2026-12-08.

- [Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
- [Windows authentication and account stores](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/credentials-processes-in-windows-authentication)

## Day 03 — What is a Domain Controller?

![Approved daily poster](../Posters/Day_03_What_Is_A_Domain_Controller.png)

### Learning objectives

Identify the role of a domain controller, trace a domain sign-in, and explain why production designs use redundancy.

### Prerequisites

Days 01–02. No domain controller or domain is needed for today's exercise.

### Concept and example

A domain controller (DC) is a server that runs AD DS and holds a copy of the directory. AD DS is the service. During a typical online domain sign-in, a joined computer finds a controller, sends an authentication request and receives the information Windows needs to establish the session. Domain Name System (DNS) helps it locate the controller. Day 07 explains how.
If a company has a single controller and it becomes unreachable, users may lose access to services that need live domain validation. Windows can sometimes sign in using cached information for a previously signed-in user, depending on local policy and the state of the account information. A cached desktop session is not proof of working access to domain resources.

### Implementation walkthrough

1. Draw three boxes for the person, their Windows PC, and DC01. Put the account on the directory side and the sign-in prompt on the PC side.
2. Trace a typical online sign-in. Mark the lookup for a controller, the request to verify the account, and the result.
3. Imagine DC01 is temporarily unavailable. Identify a first sign-in and a previously used account as two different test cases. Explain why neither case guarantees access to a protected share.

### Expected results and verification

You can distinguish a domain controller from a file server and explain why a production domain normally has at least two controllers on separate failure domains. This course uses one controller to keep the isolated lab small.

### Common mistakes and troubleshooting

Do not treat a functioning desktop as evidence that the domain is reachable. Check the account context, DNS settings and controller discovery on Day 11 or Day 15 before changing anything.

### Practical exercise

Explain what a support technician learns from “I can sign in but cannot open the share.” Name one observation that would distinguish a cached session from a current domain connection.

### Chapter completion checklist

- [ ] I can explain what a DC does and why more than one is used in production.
- [ ] I understand why cached sign-in and live access can behave differently.

### Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Cached domain sign-in](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/cached-domain-logon-information)
- [Virtualized domain controller deployment and redundancy](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/virtualized-domain-controller-deployment-and-configuration)

## Day 04 — Build Your Own AD Lab

![Approved daily poster](../Posters/Day_04_Build_Your_Own_AD_Lab.png)

### Learning objectives

Build two supported virtual machines and connect them to a dedicated isolated network.

### Prerequisites

A compatible physical host with hardware virtualization, 16 GB RAM recommended and 120–150 GB free SSD space recommended, plus space for installers, updates and any supported checkpoints. SSD means solid-state drive. Confirm host OS and CPU support. Steps in this course assume a compatible x64 host and matching x64 ISO images. An ISO is a disk image used as installation media.

### Concept and example

A virtual machine (VM) behaves like a computer with its own operating system, disk and network adapter. A virtual switch connects VMs like an office network switch. Use one private network to let Demo Company's two VMs communicate without bridging them to your real network. The name shown in the hypervisor labels a VM. The Windows computer name is set independently inside its guest operating system.

### Implementation walkthrough

### Hyper-V
1. Check Task Manager → Performance → CPU → Virtualization. If disabled, consult the host vendor's firmware documentation for Intel VT-x or AMD-V/SVM. Verify processor support including second-level address translation (SLAT). Have the host recovery key available before changing firmware settings. On supported Windows editions, search for Turn Windows features on or off, enable Hyper-V, and restart. Hyper-V Manager opens from Start.
2. In Hyper-V Manager select the local host → Virtual Switch Manager → New virtual network switch → Private → Create Virtual Switch. Name it AD Lab Private and apply. Private permits traffic among VMs on this host only.
3. Select New → Virtual Machine. For each VM choose Generation 2 and AD Lab Private. Set Startup memory to 4096 MB, create the virtual disk, and choose the official installation ISO on Installation Options, or attach it later under VM Settings → SCSI Controller → DVD Drive. After creation, use Settings → Processor to set two virtual processors.
4. Name the server VM DC01 with a 60 GB virtual disk. Name the client VM CLIENT01 with a virtual disk of at least 64 GB. For CLIENT01 open Settings → Security, enable Secure Boot using the Microsoft Windows template and enable Trusted Platform Module (TPM). TPM is a security component, and the VM uses a virtual TPM 2.0. Verify the virtual DVD boots before changing security settings.
### VirtualBox
1. Install a supported Oracle VirtualBox release for the host. In VirtualBox Manager select New, choose the matching Windows 64-bit guest type and ISO, and skip unattended installation if you want to follow the manual setup screens.
2. Allocate two virtual processors and 4096 MB RAM to each VM. Create a 60 GB disk for DC01 and one at least 64 GB for CLIENT01. In CLIENT01 settings enable UEFI firmware and use the supported Secure Boot and TPM 2.0 options. Setting names and views vary by VirtualBox release. Keep Secure Boot and virtual TPM enabled for Windows 11 and follow the Oracle manual if you need to provision the Secure Boot keys.
3. In Settings → Network → Adapter 1, enable the adapter, set Attached to to Internal Network and enter the identical network name AD-Lab in both VMs. Keep Cable Connected enabled. Use Settings → Storage to attach and verify the ISO if it was not selected during creation.
### Temporary internet access during setup
1. Download installers on the host. For Windows setup, activation, or updates requiring outbound connectivity, shut down the VM as appropriate and temporarily move its single adapter to a trusted outbound NAT network (Hyper-V Default Switch where available, or VirtualBox NAT). Use automatic IP and DNS on that temporary adapter, keep the firewall enabled, and configure no port forwarding or bridging.
2. Complete Windows 11 setup on its supported edition and account path, and activate the licensed copy. Microsoft requires internet and a Microsoft account during personal-use Windows 11 Pro setup. For work or school paths use only the supported options applicable to your licensing and organization. An isolated adapter alone does not provide internet. Do not bypass setup, TPM or activation requirements.
3. After activating and installing baseline updates, shut down and restore the single adapter to the private/internal network. Remove temporary adapters if used. Set course IPv4 settings only on the isolated network. Do this on DC01 before promoting it. For future updates of the promoted DC, prefer official Microsoft Update Catalog packages downloaded separately or an approved controlled update path. Keep AD DNS intact and never publish/forward DC services.

### Expected results and verification

Two VM entries have the approved RAM and disk settings. Their network selectors match. CLIENT01 has supported UEFI, Secure Boot and virtual TPM 2.0. The VMs are prepared for setup without any external bridge or incoming port forwarding.

### Common mistakes and troubleshooting

Two identically named VMs can still have different switch names. Hyper-V Internal and VirtualBox Internal Network are different isolation models. Use Hyper-V Private for this lab. If a guest is slow or installation runs out of space, free host capacity or allocate more space within supported settings. Do not bypass guest requirements.

### Practical exercise

Record both VM resource allocations and the private network name. Explain when outbound NAT is needed and demonstrate, from VM settings, that both machines return to isolation.

### Chapter completion checklist

- [ ] Host meets virtualization and capacity requirements.
- [ ] Both VMs use the same isolated network and official media.
- [ ] Windows 11 virtual security hardware is enabled.

### Official documentation

Reference links reviewed 2026-12-08.

- [Hyper-V hardware requirements](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/host-hardware-requirements)
- [Create a Hyper-V virtual machine](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v)
- [Hyper-V networking and private switches](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/plan-hyper-v-networking-in-windows-server)
- [Oracle VirtualBox User Guide](https://download.virtualbox.org/virtualbox/7.2.8/UserManual.pdf)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Windows 11 system and setup requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- [Download Windows 11 from Microsoft](https://www.microsoft.com/software-download/windows11)
- [Windows Server 2025 Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025)
- [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/)

## Day 05 — Install Windows Server

![Approved daily poster](../Posters/Day_05_Install_Windows_Server.png)

### Learning objectives

Install Windows Server 2025 Standard Evaluation with Desktop Experience. Set the Windows computer name and isolated IPv4 address.

### Prerequisites

Day 04 completed. Use the official Windows Server 2025 Evaluation ISO and the DC01 VM, with its empty virtual disk. Use the Hyper-V VM Connection console or VirtualBox VM window.

### Concept and example

Windows Server is the operating system. Desktop Experience provides the graphical management interface. AD DS is a role installed later. Think of Windows Server as the building and AD DS as the service that will occupy it.

### Implementation walkthrough

1. With DC01 off, attach the server ISO to the virtual DVD drive. Start the VM and boot the ISO, pressing a key when prompted. Choose the language, regional format and keyboard. Choose Install Windows Server and the clean-install acknowledgment only for the empty lab disk.
2. On Select image choose Windows Server 2025 Standard Evaluation (Desktop Experience). Review and accept the applicable terms. Select the unallocated virtual disk of roughly 60 GB. Confirm the destination and install. After restart boot from the installed disk. If the installer starts over, eject the ISO or fix the boot order.
3. Set the built-in local Administrator password when prompted. Use a unique strong password and store it securely. Sign in as Administrator. In Hyper-V use the VM Connection Ctrl+Alt+Delete action when needed. In VirtualBox use the keyboard command in the VM window's Input menu.
4. The evaluation expires after 180 days and Microsoft requires internet activation within the first 10 days. While DC01 is still standalone, use the temporary outbound setup from Day 04. Verify the evaluation activation status, for example with `slmgr.vbs /xpr` from an administrative session. Apply updates and reboot if requested. Restore the lab adapter to the isolated network before configuring the static address or promoting the server.
5. On DC01 open Start → Server Manager → Local Server. Select Computer name, then Change in System Properties. Set DC01, confirm, and restart the VM. This renames Windows inside the VM.
6. Inside DC01 press Win + R and enter `ncpa.cpl`. Right-click the lab Ethernet adapter → Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties. Select Use the following IP address. Enter 192.168.50.10 and 255.255.255.0. Leave Default gateway blank. Leave DNS unset until Day 06. Select OK, then close the adapter properties. Use the VM console if network connectivity changes.

### Expected results and verification

Run `hostname` and `ipconfig /all` on DC01. Confirm DC01, IPv4 192.168.50.10, mask 255.255.255.0, a blank gateway and DHCP disabled for the lab adapter. DHCP means Dynamic Host Configuration Protocol, the service that can assign addresses automatically.

### Common mistakes and troubleshooting

A command prompt-only login often indicates that Server Core was installed. Review the edition in the VM and reinstall the correct image on the empty lab disk if necessary. If the IPv4 address is 169.254.x.x, check the lab adapter and reapply its static configuration. Activation requires legitimate media and the applicable license terms.

### Practical exercise

Record the expected and observed hostname and IPv4 settings. Verify that the host's own network configuration and other attached drives were untouched.

### Chapter completion checklist

- [ ] Windows Server Desktop Experience is installed on DC01.
- [ ] The Administrator account works and evaluation activation was checked.
- [ ] DC01 has the approved static address on the isolated switch.

### Official documentation

Reference links reviewed 2026-12-08.

- [Windows Server hardware requirements](https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements)
- [Install Windows Server from installation media](https://learn.microsoft.com/en-us/windows-server/get-started/install-windows-server)
- [Windows Server 2025 Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025)
- [Rename servers and configure static IPv4](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/core-network-guide)
- [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/)

## Day 06 — Install Active Directory

![Approved daily poster](../Posters/Day_06_Install_Active_Directory.png)

### Learning objectives

Install the AD DS role, then promote DC01. Create the first forest and domain, install DNS, and verify the resulting controller.

### Prerequisites

DC01 is updated and isolated, with the server address 192.168.50.10/24 configured. Sign in to the VM with the appropriate local administrator account. A forest is the top-level structure in AD DS.

### Concept and example

Installing the AD DS role places the required software on Windows Server. Promotion configures the role to run as a domain controller. Demo Company will create a new forest with its first domain, ad.example.com. The name uses a reserved documentation namespace and is intended for this isolated course. In production use a properly planned namespace under a DNS name the organization controls.

### Implementation walkthrough

1. Open Server Manager → Manage → Add Roles and Features. Choose Role-based or feature-based installation and select DC01. In Server Roles select Active Directory Domain Services, accept Add Features for the requested management tools, then continue through Confirmation and choose Install.
2. After installation select the Server Manager notification flag → Promote this server to a domain controller. In Deployment Configuration choose Add a new forest. For Root domain name enter `ad.example.com`. Continue to Domain Controller Options.
3. Leave DNS Server selected and keep Global Catalog selected for the first controller. Use supported functional levels. A functional level controls compatibility and feature availability. With this single Windows Server 2025 controller, keep a supported wizard selection appropriate for the lab. Enter a strong, unique Directory Services Restore Mode (DSRM) password and confirm it. DSRM is a recovery mode for servicing the directory when AD DS is offline. Store that secret separately from normal sign-in credentials.
4. Continue through DNS Options. In this lab there is no parent DNS zone to delegate from, so a delegation warning can be expected. Review other warnings before continuing. Under Additional Options confirm the short NetBIOS domain name is `AD`. Keep the default database, log and SYSVOL locations for this lab. SYSVOL contains domain files used by features such as Group Policy.
5. Review Options → Prerequisites Check. Resolve blocking errors, then select Install. Let the VM restart. Sign in with the appropriate administrative domain context. On the first controller you can use `AD\Administrator` for deployment tasks. Use standard accounts for ordinary work.
6. Open `ncpa.cpl` → lab adapter Properties → IPv4 Properties. Set Preferred DNS server to 192.168.50.10. Leave gateway and alternate DNS blank. Recheck with `ipconfig /all`. Run `dsa.msc` to see the domain. Run `dnsmgmt.msc` to open DNS Manager and look for Forward Lookup Zones, including ad.example.com and its AD service records.

### Expected results and verification

DC01 becomes the first domain controller for ad.example.com. In an elevated session, `dcdiag` can help check controller health. Domain discovery from DC01 using `nltest /dsgetdc:ad.example.com` should identify DC01. If a check reports irrelevant internet resolution failures, investigate the context and verify internal service records independently.

### Common mistakes and troubleshooting

Installing the role alone leaves the server unpromoted. Avoid using a public resolver in the DC's adapter settings. A missing DNS Server selection or failed promotion needs correction before the client lesson. Record the actual prerequisite errors and address each instead of skipping checks.

### Practical exercise

Explain the difference between adding the role and promotion. Verify the domain name, short name and DNS address, and note where recovery credentials are stored without recording the password.

### Chapter completion checklist

- [ ] AD DS role installed and promotion completed.
- [ ] Domain ad.example.com, short name AD and DNS 192.168.50.10 verified.
- [ ] DSRM secret stored securely.

### Official documentation

Reference links reviewed 2026-12-08.

- [Install and deploy AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [AD DS Configuration Wizard pages](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/ad-ds-installation-and-removal-wizard-page-descriptions)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [IANA example domains](https://www.iana.org/help/example-domains)

## Day 07 — Understanding DNS

![Approved daily poster](../Posters/Day_07_Understanding_DNS.png)

### Learning objectives

Explain name and service lookup. Prepare CLIENT01, point it at DC01 for DNS and verify the records AD DS needs.

### Prerequisites

DC01 is a running controller hosting DNS. CLIENT01 is attached to the same private/internal network after any temporary setup connectivity. Use authorized local administrator rights on CLIENT01 to change settings.

### Concept and example

DNS maps names to information. An A record maps a name to an IPv4 address. A Service (SRV) record tells a computer where a service is provided, including the target server and port. For AD, the client asks DNS which server offers a service it needs, and then contacts the controller identified in the answer. Think of finding the person responsible for a task before calling their extension.

### Implementation walkthrough

1. If CLIENT01 is empty, attach the official Windows 11 ISO and boot it. Select regional and keyboard options and install Windows 11 Pro to the empty client virtual disk. Follow Day 04 for supported network setup and account requirements, activate with a legitimate license, then update Windows. Return the VM's single adapter to the same isolated virtual switch as DC01.
2. Inside CLIENT01 open Settings → System → About → Rename this PC. Enter CLIENT01 and restart. The Windows computer name is separate from the hypervisor VM name. Verify with `hostname`.
3. On CLIENT01 run `ncpa.cpl`, open the lab Ethernet adapter's Properties, then Internet Protocol Version 4 (TCP/IPv4) → Properties. Enter 192.168.50.20 with subnet mask 255.255.255.0. Leave gateway blank. Set Preferred DNS to 192.168.50.10 and leave Alternate DNS blank. Apply and confirm with `ipconfig /all`.
4. In CLIENT01 Command Prompt run both queries shown below. The first tests domain name resolution. The second asks for SRV records for directory services on domain controllers. An answer should identify dc01.ad.example.com as the target. Lightweight Directory Access Protocol (LDAP) is used for directory access.
5. If results are unexpected, ask DNS directly with `nslookup ad.example.com 192.168.50.10`. Confirm the correct network and interface settings on both machines. Use DNS Manager on DC01 to confirm the records exist. A DNS display of Unknown for the server may mean a missing reverse record, and does not alone mean the forward lookup failed.

### Commands on CLIENT01

    hostname
    ipconfig /all
    nslookup ad.example.com
    nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com

### Expected results and verification

CLIENT01 shows 192.168.50.20/24 and DNS 192.168.50.10. The A query should include 192.168.50.10 in this one-controller lab. The SRV answer should identify DC01. CLIENT01 is still in its workgroup at the end of this lesson.

### Common mistakes and troubleshooting

Typing a public DNS server into the client makes AD discovery unreliable or impossible. If requests time out, compare the switch names, guest IPs, and the DNS service on DC01. A ping failure alone can reflect firewall behavior, so verify the service with a DNS query.

### Practical exercise

Write down the A result and the SRV target, then explain why those answers provide different information.

### Chapter completion checklist

- [ ] Windows 11 Pro was installed and Windows was renamed CLIENT01.
- [ ] IP, subnet and AD DNS are correct.
- [ ] A and SRV lookups provide the expected targets.

### Official documentation

Reference links reviewed 2026-12-08.

- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Windows 11 system and setup requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- [Rename servers and configure static IPv4](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/core-network-guide)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)

## Day 08 — Active Directory Structure

![Approved daily poster](../Posters/Day_08_Active_Directory_Structure.png)

### Learning objectives

Explain forest, tree, domain and Organizational Unit (OU). Identify their relationship in the course lab.

### Prerequisites

Days 06–07 completed. Use DC01 with an authorized account that can read the directory.

### Concept and example

A forest is the top-level Active Directory structure and its security boundary. One or more domains with a contiguous DNS naming hierarchy form a tree. A domain is a partition of the directory and a scope for administration. An Organizational Unit is a container inside a domain. It groups objects to help administrators organize them, delegate a task or target Group Policy. An OU is not a security boundary.
Demo Company's practice environment has one forest, one tree and one domain named ad.example.com. The HR, Finance and IT labels represent planned OUs at this stage. A tree with a child domain might use a name such as a department subdomain, but this lab needs none.

### Implementation walkthrough

1. On DC01 press Win + R, enter `dsa.msc`, and select OK. This opens Active Directory Users and Computers (ADUC). You can also find it under Server Manager → Tools.
2. Expand ad.example.com. Identify the built-in containers and the Domain Controllers OU. Do not move objects or change properties.
3. Draw the single forest containing one tree and one domain. Place the three planned departmental OUs under that domain. Label the forest as the security boundary and the OUs as organization and administration scopes.

### Expected results and verification

The domain appears in the console. The approved departmental OUs are still planned. If some objects already exist from a practice attempt, verify your lab history before redoing creation.

### Common mistakes and troubleshooting

OU placement does not grant access to a folder. A container such as Users is not necessarily an OU. When unsure, check the object's Properties and location or use the documented OU creation workflow on Day 09.

### Practical exercise

Draw a simple hierarchy showing where an HR user would live. Explain why the shared folder's permissions are a separate decision.

### Chapter completion checklist

- [ ] I can explain all four terms and locate ad.example.com.
- [ ] I can account for the three OUs planned for Day 09.

### Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)

## Day 09 — Create Your First OU

![Approved daily poster](../Posters/Day_09_Create_Your_First_OU.png)

### Learning objectives

Create three OUs immediately below the domain and verify their names and deletion protection.

### Prerequisites

DC01 has a healthy domain, and your signed-in account has permission to create OUs at its root. Use an authorized administrative account for this exercise.

### Concept and example

Administrators can organize accounts and computers by responsibility, delegate a narrow task such as account maintenance to an authorized team, or link a policy to selected OUs. Demo Company places HR, Finance and IT directly below the domain because the sample departments need independent administration scopes.

### Implementation walkthrough

1. On DC01 press Win + R, run `dsa.msc` and expand ad.example.com. Right-click the domain name itself → New → Organizational Unit.
2. In New Object - Organizational Unit enter `HR`, leave Protect container from accidental deletion selected, and choose OK.
3. Return to ad.example.com and repeat the same operation for `Finance` and `IT`. Avoid nesting either under HR. Select the domain and use Action → Refresh, or press F5, if the tree has not refreshed.
4. Confirm HR, Finance and IT appear at the same level directly below the domain. To verify protection, use View → Advanced Features if needed, then right-click each OU → Properties → Object. Check the protection setting. Make no other changes.

### Expected results and verification

Three distinct, protected OUs are visible at the domain root. A name that exists beneath another OU does not satisfy this exercise.

### Common mistakes and troubleshooting

If New → Organizational Unit is unavailable, confirm you right-clicked the domain or an OU and have the required rights. If creation is denied, check the account and the permissions delegated for the domain root. Avoid disabling accidental deletion protection as a workaround.

### Practical exercise

Name one support task that could be delegated for HR and one change that should remain with central administrators.

### Chapter completion checklist

- [ ] HR, Finance and IT exist directly under ad.example.com.
- [ ] Each OU retains protection from accidental deletion.

### Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [New-ADOrganizationalUnit and deletion protection](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit)

## Day 10 — Create Your First AD User

![Approved daily poster](../Posters/Day_10_Create_Your_First_AD_User.png)

### Learning objectives

Create one named domain account per OU and explain the User Principal Name (UPN) used to sign in.

### Prerequisites

The three departmental OUs exist. Use an authorized account on DC01 that can create users and set passwords in those OUs. Have separate, strong temporary passwords available from a secure tool.

### Concept and example

A local account lives on one Windows computer. A domain user is created in AD DS. Its UPN is the username plus DNS suffix, such as hr.user@ad.example.com. The earlier Windows sign-in format uses a short domain name, such as AD\hr.user. These sign-in names point to the same account. A UPN can look like an email address without implying the account has a mailbox.

### Implementation walkthrough

1. Run `dsa.msc`. Expand ad.example.com, right-click HR → New → User. In the wizard use Demo as First name and HR as Last name. Verify Full name reads Demo HR.
2. In User logon name type only `hr.user` and select `@ad.example.com` in the adjacent suffix field. Verify the pre-Windows 2000 field shows the short domain AD and logon name hr.user. Choose Next.
3. Enter and confirm a unique temporary password that meets the domain password policy. Select User must change password at next logon. Leave Account is disabled clear for this exercise. Choose Next, review the details, and select Finish.
4. Repeat in Finance for Demo Finance with `finance.user@ad.example.com`. Enter only finance.user in the username field. Repeat in IT for Demo IT with `it.user@ad.example.com`. Enter only it.user, choosing the same suffix.
5. Select each OU and locate its user. Open Properties → Account and confirm the UPN and legacy name. Do not add access groups yet. The learner will test the HR sign-in on Day 11.

### Expected results and verification

Demo HR, Demo Finance and Demo IT appear in their corresponding OUs with the correct usernames. Confirm they are enabled and set to change their temporary password at first sign-in.

### Common mistakes and troubleshooting

Typing the full UPN into the username field duplicates the suffix or is rejected. If password creation fails, check the policy and choose a compliant one without weakening the policy. If the wrong OU was selected, verify the object and its intended location before correcting it.

### Practical exercise

For each user, match the display name, UPN, short sign-in name and OU. Keep actual passwords out of records and screenshots.

### Chapter completion checklist

- [ ] All three users appear in the right OUs.
- [ ] Each account has the approved UPN and a unique temporary password.

### Official documentation

Reference links reviewed 2026-12-08.

- [Manage user accounts in AD Users and Computers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
- [User name formats](https://learn.microsoft.com/en-us/windows/win32/secauthn/user-name-formats)

## Day 11 — Join a Computer to the Domain

![Approved daily poster](../Posters/Day_11_Join_A_Computer_To_The_Domain.png)

### Learning objectives

Join CLIENT01 to ad.example.com and verify the first HR domain sign-in.

### Prerequisites

Windows 11 Pro on CLIENT01. Confirm DC01 is reachable and preferred DNS is 192.168.50.10. Use an administrator on CLIENT01 and separately authorized domain-join credentials. Windows Home cannot join a traditional AD DS domain.

### Concept and example

Joining establishes a computer identity and trust with the domain. This allows the PC to use centralized authentication and supported management. A computer account and the employee's account are distinct. The account used to authorize the join is not the regular account used to sign in afterward.

### Implementation walkthrough

1. From CLIENT01 run `ipconfig /all`, both Day 07 DNS queries, and `nltest /dsgetdc:ad.example.com`. Confirm you can discover DC01. Check the clock and time zone before continuing.
2. Press Win + R → `sysdm.cpl` → Computer Name → Change. Under Member of choose Domain. Enter `ad.example.com` and select OK.
3. Enter authorized domain-join credentials when prompted. If Windows confirms the join, dismiss the message and restart CLIENT01.
4. At the Windows sign-in screen choose Other user and enter `AD\hr.user` or its UPN. Enter the temporary password, then follow the password-change prompt. Sign in with the new password. Use domain administrator credentials only for authorized administrative work.
5. Open Command Prompt and run `whoami`. It should show the HR account, for example `ad\hr.user`. Check Computer Name in System Properties and confirm Domain is ad.example.com. On DC01 verify that the computer object exists in the expected default Computers container unless delegation or a pre-staged object changes its location.

### Expected results and verification

CLIENT01 is joined to ad.example.com. The HR domain user has a working Windows profile and completed the password change. A new domain sign-in requires working controller connectivity.

### Common mistakes and troubleshooting

Check that you joined the DNS domain name, not just AD. If the join fails, review DNS discovery, time, Windows edition and your join rights. A stale computer object or reuse restrictions can block a join even when a controller responds. See the troubleshooting resource before making account changes.

### Practical exercise

Record membership and sign-in identity separately. Explain why whoami alone cannot verify which domain the PC belongs to.

### Chapter completion checklist

- [ ] CLIENT01 shows ad.example.com as its domain.
- [ ] AD\hr.user signed in and changed the temporary password.

### Official documentation

Reference links reviewed 2026-12-08.

- [Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
- [Troubleshoot domain join failures](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)
- [Netjoin domain join hardening and account reuse](https://support.microsoft.com/en-us/topic/kb5020276-netjoin-domain-join-hardening-changes-2b65a0f3-1f4c-42ef-ac0f-1caaf421baf8)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)

## Day 12 — Active Directory Groups

![Approved daily poster](../Posters/Day_12_Active_Directory_Groups.png)

### Learning objectives

Create Global Security groups and manage members without confusing membership with OU placement.

### Prerequisites

The three OUs and domain users exist. Use an account authorized to create groups and manage their membership in ADUC.

### Concept and example

Security groups are identities that can be assigned permissions. Distribution groups are mainly for email distribution and are not used to grant access. Global is a scope that suits this single-domain lab. Adding a user to a security group is a separate operation from placing their object in an OU.

### Implementation walkthrough

1. On DC01 run `dsa.msc`. Open HR, right-click HR → New → Group. Enter `HR_Users`. Under Group scope choose Global. Under Group type choose Security. Select OK.
2. Open HR_Users → Properties → Members → Add. Enter `hr.user`, select Check Names, verify the HR identity in ad.example.com, and confirm. Choose Apply or OK to save the change.
3. Repeat in Finance for Finance_Users with finance.user. Repeat in IT for IT_Users with it.user. Review each group's scope, type and Members list.
4. On CLIENT01 sign out of the HR session and sign back in as the same domain user. Run `whoami /groups` from that session. Look for the HR group. The access token is Windows' record of the user and their groups for a sign-in session.

### Expected results and verification

HR_Users contains hr.user, Finance_Users contains finance.user, and IT_Users contains it.user. These memberships do not create share access until permissions are set on Day 13.

### Common mistakes and troubleshooting

A group with the wrong type can't be used for permissions. An account already signed in may keep its old access token. Verify DC01 has the expected direct membership, then sign out and back in before testing. Do not add ordinary users to administrative groups to resolve an access problem.

### Practical exercise

Compare the Members tab for all three groups. Explain what would happen to the permissions assigned to HR_Users when a new approved member joins it.

### Chapter completion checklist

- [ ] All three groups are Global and Security.
- [ ] Each group contains its matching domain user.

### Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Manage user accounts in AD Users and Computers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)

## Day 13 — Shared Folder Permissions

![Approved daily poster](../Posters/Day_13_Shared_Folder_Permissions.png)

### Learning objectives

Create three department shares, apply share and NTFS permissions separately, and test permitted and denied access.

### Prerequisites

CLIENT01 is joined and DC01 has the three Global Security groups with verified members. Use authorized administrative rights on DC01. Keep a record of the original permissions and use empty folders with fictional content only.

### Concept and example

Share permissions apply when files are accessed through a network share. NTFS (New Technology File System) permissions apply to the underlying files and folders, including through a share. Network access must be granted by both layers. For example, Share Change plus NTFS Read permits reading through the network but not editing. An OU does not grant either permission. Use DC01 only for this isolated lab. A separate member file server is the normal production design.

### Implementation walkthrough

### Make the folders and configure Advanced Sharing
1. On DC01 open File Explorer. Create `C:\LabShares`, then folders HR, Finance and IT inside it. Add harmless practice files if needed. Verify you are working inside the lab VM.
2. Right-click HR → Properties → Sharing → Advanced Sharing. Select Share this folder. Enter share name HR and choose Permissions.
3. Select Add, set Locations to the lab domain if necessary, type `AD\HR_Users`, choose Check Names and verify the resolved group. Select Allow for Change and Read. Ensure authorized administrators have necessary share access. Review existing principals and remove unintended broad grants only after the correct group and administrator paths are present. Leave Deny entries unset in this exercise. Apply.
### Configure the NTFS permissions
1. Open the HR folder Properties → Security → Edit → Add. Resolve AD\HR_Users and select Allow for Modify. The resulting subordinate permissions may include read and write. Apply to the folder and its contents for the exercise.
2. Under Security → Advanced, review who has access, the Applies to scope and where each entry is inherited from. Preserve Administrators and SYSTEM access. Do not strip all inherited entries. If inappropriate broad permissions come from the parent, correct the parent only when the scope is intended for all its children. Otherwise, on the target choose Disable inheritance → Convert inherited permissions into explicit permissions. Review and remove only inappropriate entries. Confirm administrators retain the required access before applying. Review existing files if permission propagation or ownership differs.
3. Repeat the share and NTFS steps for Finance with Finance_Users and IT with IT_Users. Verify each share name matches its folder. Do not grant HR any Finance or IT access for the lab test.
### Test from CLIENT01
1. Sign in as `AD\hr.user` after refreshing membership. In a new File Explorer window enter `\\DC01\HR`. Expect access. Create a harmless test file to verify Modify, then remove it if desired.
2. Open `\\DC01\Finance`. Expect access denied if the HR account has no other applicable grants. Use a fresh sign-in session if Windows is using another identity for an existing connection.
3. If the result differs, confirm the active account and token with `whoami` and `whoami /groups`. On DC01 compare share permissions, NTFS Security and Advanced → Effective Access. Effective Access helps inspect NTFS permissions; verify the share layer separately. Distinguish access denial from an unreachable server or share name typo before changing permissions.

### Expected results and verification

The three shares map only to the appropriate department folders. A regular HR session can access and modify content in HR and cannot open Finance under the intended grants. Verify any unexpected success as carefully as an unexpected denial.

### Common mistakes and troubleshooting

Sharing a folder is not the same as configuring NTFS access. A broad inherited Allow can still grant access through a group. Check group memberships and both permission layers. An administrator session can hide a misconfiguration, so test with the intended standard user.

### Practical exercise

Write a small access matrix listing expected read and modify results for HR, Finance and IT. Test HR on both an allowed and a denied path.

### Chapter completion checklist

- [ ] Each share and folder permission uses the intended departmental group.
- [ ] Administrators and SYSTEM retain necessary access.
- [ ] Standard-user allow and deny tests match expectations.

### Official documentation

Reference links reviewed 2026-12-08.

- [Windows access control overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control)
- [Windows SMB overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)

## Day 14 — Create Your First Group Policy

![Approved daily poster](../Posters/Day_14_Create_Your_First_Group_Policy.png)

### Learning objectives

Create a Group Policy Object (GPO), link it to the HR OU and verify the user policy on CLIENT01.

### Prerequisites

HR OU and hr.user exist, CLIENT01 is domain-joined, and you can sign in as HR. Use a separate authorized account on DC01 that can create and link GPOs.

### Concept and example

A GPO holds Windows settings. A link attaches the GPO to a site, domain or OU. User Configuration applies according to a user's scope under normal processing, and Computer Configuration follows the computer's scope. Links inherited from parent containers can contribute settings. Link the demonstration to HR only. It follows hr.user to the applicable Windows computer even when the computer object is not in HR.

### Implementation walkthrough

1. On DC01 press Win + R → `gpmc.msc`. Expand Forest: ad.example.com → Domains → ad.example.com. Right-click the HR OU and choose Create a GPO in this domain, and Link it here.
2. Enter `HR - Restrict Control Panel`, then select OK. Confirm the link appears under HR. Right-click the new linked GPO → Edit.
3. Follow User Configuration → Policies → Administrative Templates → Control Panel. Open Prohibit access to Control Panel and PC settings. Choose Enabled → Apply → OK. Close the editor.
4. On CLIENT01 sign in as AD\hr.user. In that user's Command Prompt run `gpupdate /force`, then `gpresult /r`. Look under the user settings section for Applied Group Policy Objects. If Windows requests a sign-out, do it and sign in again before rechecking.
5. Try opening Control Panel and Settings. Expect the restriction under the HR account. Check a different department account if authorized and confirm the demonstration GPO is outside its scope. For rollback in the lab, disable only the HR link or set the specific setting to Not Configured if appropriate, then refresh and verify.

### Expected results and verification

The GPO appears in the HR user's applied settings. Control Panel or Settings access is restricted. Domain membership and DNS should remain healthy. If the GPO appears but the effect differs, check for conflicting policies and version-specific behavior.

### Common mistakes and troubleshooting

Linking at the domain root affects too many users. Selecting Computer Configuration for a user-specific test changes the applicability. If the GPO is denied or absent, check the HR user's OU, link status, inheritance, any filtering, network access to the domain, and the actual sign-in context before changing security filtering.

### Practical exercise

Write down which user is in scope and why, then demonstrate verification in gpresult and the Windows interface.

### Chapter completion checklist

- [ ] The named GPO is linked to the HR OU only.
- [ ] The user setting is enabled, applied and observed on CLIENT01.

### Official documentation

Reference links reviewed 2026-12-08.

- [Create a Group Policy Object](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/new-gpo)
- [Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- [Prohibit access to Control Panel and PC settings](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-controlpanel)
- [gpupdate command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate)
- [gpresult command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)

## Day 15 — Daily AD Administration

![Approved daily poster](../Posters/Day_15_Daily_AD_Administration.png)

### Learning objectives

Practice safe account operations, verify the expected access and troubleshoot common sign-in or policy issues.

### Prerequisites

Days 01–14 completed. Use authorized lab administrative credentials on DC01. For production requests, confirm the requester's identity using approved procedures, confirm authorization and scope, and record the required approval or ticket before any sensitive change.

### Concept and example

A support request is a sequence of checks and a controlled change. A user who forgot a password, a user whose account locked, and a user who lost group access need different remedies. In the lab, Demo Finance can be used for a reversible workflow. Avoid altering the verified HR setup if it is needed for later checks.

### Implementation walkthrough

1. Create an account with the Day 10 wizard when authorized. Choose the correct OU, check for duplicates, verify required identity details and handle temporary credentials through an approved channel. In this course the final validated lab inventory remains the three approved users.
2. Reset a forgotten password: in `dsa.msc`, locate the intended user and check Properties → Account. Right-click the user → Reset Password. Set a unique temporary password, require change at next logon when appropriate, and transmit it through an approved confidential method. Confirm sign-in with the account holder using the approved process.
3. Unlock a locked account: open user Properties → Account and select the available unlock option for a locked account, or use the unlock option on the password reset dialog when applicable. Record the cause first if repeated lockouts suggest a stale credential in an app or scheduled task. An account can be disabled independently of being locked.
4. Disable or enable: right-click the correct user → Disable Account or Enable Account as authorized. Confirm Properties → Account reflects the change. Disabling an account does not necessarily end existing sessions immediately. In production follow the separate session revocation procedure where relevant.
5. Adjust membership: open the group Properties → Members → Add or Remove. Verify the change, then refresh the user's sign-in session before testing access. To move an object, right-click it → Move and choose the authorized OU. Check the new location, delegated rights and expected policy effects.
6. Troubleshoot sign-ins from CLIENT01: check `whoami`, `ipconfig /all`, `nslookup ad.example.com`, and `nltest /dsgetdc:ad.example.com`. If the account is healthy, compare clock status using `w32tm /query /status`. For Group Policy run `gpupdate /force` and `gpresult /r` in the affected user's session.

### Expected results and verification

Each change has an observed result in ADUC and, when applicable, a matching result on CLIENT01. Restore any temporary course changes. Keep the original group membership and HR policy available for the final check.

### Common mistakes and troubleshooting

Avoid resetting a password before verifying identity. Review whether a sign-in issue is about DNS, time, account state, credentials or an existing token. Do not disable account protection or bypass authorization to clear a ticket.

### Practical exercise

In the isolated lab, confirm one approved practice account can be disabled and re-enabled. Verify its state before and after. Then use the final validation checklist to record the evidence supporting each course outcome.

### Chapter completion checklist

- [ ] Built an isolated VM lab and installed Windows Server.
- [ ] Deployed an AD domain and verified DNS.
- [ ] Created OUs, users and groups and joined CLIENT01.
- [ ] Tested shared folder access and verified the HR user policy.
- [ ] Can distinguish password, account state, DNS and policy issues.

### Official documentation

Reference links reviewed 2026-12-08.

- [Manage user accounts in AD Users and Computers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [gpresult command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)

## Lab Configuration

### Host and virtual machines

- Host: compatible x64 system, virtualization enabled, 16 GB RAM and 120–150 GB free SSD recommended. Allow extra space for media, updates and supported checkpoints.
- DC01: Windows Server 2025 Standard Evaluation with Desktop Experience, 2 virtual CPUs, 4 GB RAM, 60 GB virtual disk.
- CLIENT01: Windows 11 Pro, 2 virtual CPUs, 4 GB RAM, at least 64 GB virtual disk, Generation 2 on Hyper-V or supported UEFI in VirtualBox, Secure Boot and virtual TPM 2.0.
- Set the VM label and the separate Windows computer name to the approved names.

### Isolated network

- Use the same Hyper-V Private Switch or VirtualBox Internal Network on both VMs. Network 192.168.50.0/24, subnet mask 255.255.255.0 and no default gateway.
- DC01: IPv4 192.168.50.10. Set preferred DNS to 192.168.50.10 after installing AD DS and DNS.
- CLIENT01: IPv4 192.168.50.20 and preferred DNS 192.168.50.10. Leave alternate DNS blank.
- Use temporary outbound NAT for initial Windows setup, activation and updates. Restore the lab network before setting static IPs. Use no bridging, port forwarding or client public DNS.

### Domain and directory objects

- Forest and domain: ad.example.com. NetBIOS (short domain name): AD. Domain controller and DNS service: DC01.
- HR: Demo HR (`hr.user@ad.example.com`) in HR_Users.
- Finance: Demo Finance (`finance.user@ad.example.com`) in Finance_Users.
- IT: Demo IT (`it.user@ad.example.com`) in IT_Users.
- All three groups use Global scope and Security type. Each user and group is created in the matching OU.

### Shares and policy

- Share C:\LabShares\HR as HR, C:\LabShares\Finance as Finance and C:\LabShares\IT as IT. Give each group Share Change + Read and NTFS Modify. Preserve Admin and SYSTEM access.
- HR - Restrict Control Panel is a user GPO linked to HR only. The policy is Prohibit access to Control Panel and PC settings.
- ad.example.com is reserved for examples. In production use a namespace the organization owns and a separate file server.

### Official documentation

Reference links reviewed 2026-12-08.

- [IANA example domains](https://www.iana.org/help/example-domains)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Hyper-V networking and private switches](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/plan-hyper-v-networking-in-windows-server)
- [Oracle VirtualBox User Guide](https://download.virtualbox.org/virtualbox/7.2.8/UserManual.pdf)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)

## Command Reference

### Running the commands

Open Start → Command Prompt. Use a regular console unless marked elevated. For elevation, right-click Command Prompt → Run as administrator, then authorize the prompt. Commands have illustrative expectations below, not captured lab output. Run user checks in the affected user's own session.

### Identity and connection

- `hostname` — Both VMs, regular. Expect DC01 on the server and CLIENT01 on the client.
- `whoami` — Both, regular. In the Day 11 client session expect a domain-qualified name such as ad\hr.user.
- `whoami /groups` — Both, regular. On CLIENT01 after Day 12, expect the relevant departmental group after a fresh sign-in.
- `ipconfig /all` — Both, regular. Check expected hostname, adapter, address, mask, DNS and absence of a default gateway on the lab interface.
- `ipconfig /flushdns` — Both, elevated. Clears the local DNS resolver cache. Verify by querying the configured resolver again. It does not repair a missing DNS server record.
- `ping 192.168.50.10` — CLIENT01, regular. Replies show IPv4 reachability if ICMP echo is permitted. A timeout can also mean the firewall blocks echo. Do not infer that all services are down.

### DNS and controller discovery

- `nslookup ad.example.com` — CLIENT01, regular. In this lab expect the domain A answer to include 192.168.50.10.
- `nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com` — CLIENT01, regular. Expect a service answer identifying dc01.ad.example.com. This checks the locator record, not successful authentication.
- `nltest /dsgetdc:ad.example.com` — CLIENT01 or DC01, run from an authorized elevated console for consistent access. Expect DC01 and the AD domain information. Use it after verifying DNS.
- `dcdiag` — DC01, elevated with appropriate directory permissions. Reviews controller health. Inspect failing tests in context rather than assuming all connectivity problems have the same cause. External name resolution is outside this isolated lab.
- `w32tm /query /status` — Both VMs, use an authorized elevated console. Compare the reported time source and synchronization status with actual clock readings on both machines.

### Policy

- `gpupdate /force` — CLIENT01. Run in the affected user's session for user policy. Use an authorized administrative session when needed for computer-scope diagnosis. Expect a refresh or guidance to sign out or restart.
- `gpresult /r` — CLIENT01, run in the affected user's session to inspect applied user GPOs. Use elevation with suitable credentials for computer results. A non-elevated user may only see the user scope. Look for HR - Restrict Control Panel under applied user GPOs for the HR test.

### Administrative shortcuts

- `sysdm.cpl` — Both, opens System Properties. Viewing is generally available to a standard user. Changes to name or membership need appropriate administrator rights.
- `ncpa.cpl` — Both, opens Network Connections. View adapter state, use administrative rights to modify IPv4 properties.
- `dsa.msc` — DC01, opens Active Directory Users and Computers after tools are installed. Operation permissions follow directory delegation.
- `dnsmgmt.msc` — DC01, opens DNS Manager after tools are installed. Modifying DNS requires authorized DNS rights.
- `gpmc.msc` — DC01, opens Group Policy Management when installed. Creating, editing and linking require the respective delegated rights.
- `eventvwr.msc` — Both, opens Event Viewer. Standard access varies by log. Use delegated access or elevation for restricted logs such as Security.

### Official documentation

Reference links reviewed 2026-12-08.

- [Windows command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [dcdiag command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [gpupdate command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate)
- [gpresult command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)

## Troubleshooting Guide

### First observations

Reproduce only inside the isolated lab. Record the affected VM, time, account, exact error, recent changes and last known good state. Test one layer at a time: operating system and adapter, local IP and subnet, DNS, controller discovery, credentials and permissions. Preserve the firewall and other security controls. Changes to production require authorization and a rollback plan.

### Virtualization unavailable

- Symptoms and causes: VM start fails, Hyper-V is missing or Task Manager shows virtualization disabled. Causes include firmware settings, unsupported Windows edition or missing processor features.
- Diagnose and resolve: Confirm host edition, processor support and virtualization status. On an authorized host, follow its vendor documentation to enable hardware virtualization. If the host is itself a VM, check whether the supported platform exposes nested virtualization.
- Verify: Reboot if needed and start a VM. Confirm the host now reports enabled and the guest boots normally.

### Insufficient RAM or disk

- Symptoms and causes: VM pauses, setup stops or updates fail because startup RAM, the guest disk or the host storage is exhausted.
- Diagnose and resolve: Measure host memory and disk and check guest allocation. Stop other VMs safely, free host capacity and allocate at least the course sizes. Expand virtual disk and guest partition only through supported procedures, with a backup first.
- Verify: Boot both guests and check available free space before patching.

### Windows installation fails

- Symptoms and causes: A boot loop, no boot media or an edition without a graphical desktop. Typical causes are unattached or corrupt ISO, wrong boot order, or installing Server Core.
- Diagnose and resolve: Confirm official media, matching architecture, UEFI boot order and available virtual disk. Boot the ISO, verify Desktop Experience is selected on the server, and eject the ISO after installation. Do not reinstall onto a disk that might contain other data.
- Verify: Sign in through the VM console and confirm the server edition and desktop.

### Windows 11 TPM or Secure Boot check fails

- Symptoms and causes: Setup reports unsupported hardware. The VM may lack UEFI, enabled Secure Boot, a virtual TPM 2.0 or minimum CPU, RAM or disk allocation.
- Diagnose and resolve: Check the machine generation and security configuration against Microsoft or the Oracle manual. Enable the supported settings or rebuild only the empty VM with the appropriate generation. When encryption is enabled, retain recovery information before changing security hardware.
- Verify: Windows Setup accepts the VM. After installation check `msinfo32` and `tpm.msc` for the expected mode and TPM.

### VM network connectivity

- Symptoms and causes: Hosts cannot contact each other. Adapters might use different switches, a disconnected virtual cable or a leftover temporary NAT adapter.
- Diagnose and resolve: Compare hypervisor network names and NIC state, then run `ipconfig /all` in both VMs. Attach only the intended lab adapter to the same private/internal network. An ICMP timeout can be a firewall behavior.
- Verify: Use a DNS query to DC01 once DNS is installed. Before installation, verify guest configuration and switch membership from the console.

### Incorrect static IPv4

- Symptoms and causes: A self-assigned 169.254.x.x address, address conflict, wrong mask or wrong adapter.
- Diagnose and resolve: In `ncpa.cpl` identify the lab adapter and set the course addresses and 255.255.255.0 mask. Leave its gateway blank. Do not change the physical host's adapter.
- Verify: Run `ipconfig /all` in each guest and compare to the lab table.

### DNS resolution fails

- Symptoms and causes: nslookup returns a timeout or name error. DNS might point to a public server, the lab zone may be absent or the DNS service may be unavailable.
- Diagnose and resolve: Compare the default resolver with a direct lookup against 192.168.50.10. On DC01 confirm the DNS Server service and zone in DNS Manager. Correct adapter DNS and zone errors before clearing client caches.
- Verify: Query ad.example.com and check the authoritative lab answer.

### Missing AD DNS SRV records

- Symptoms and causes: A domain A lookup works but the SRV lookup returns no controller. The AD zone might be unhealthy or records may have failed to register.
- Diagnose and resolve: Query the exact _ldap._tcp.dc._msdcs record, confirm DC01's preferred DNS, inspect DNS Manager and Event Viewer, and run an authorized controller DNS diagnostic. Correct service or zone health and follow Microsoft's registration guidance. Do not invent records to hide an underlying health problem.
- Verify: Repeat the SRV lookup and use nltest to check discovery.

### Controller discovery failure

- Symptoms and causes: nltest reports no DC or returns the wrong target. Check incorrect DNS, unreachable controller, or unhealthy AD services.
- Diagnose and resolve: Test IP and DNS layers, then SRV records. Check DC01's service state and `dcdiag` as an authorized admin. Resolve service and routing issues before trying domain join again.
- Verify: `nltest /dsgetdc:ad.example.com` locates DC01.

### Domain join fails

- Symptoms and causes: Domain not found, access denied or computer account reuse blocked. Potential causes include DNS, time, edition or stale computer object rights.
- Diagnose and resolve: Confirm Windows 11 Pro, exact DNS domain, discoverable DC01 and approved join credentials. Review the domain join log under Windows' debug folder and follow Microsoft guidance for computer account reuse. Do not delete an existing object without determining ownership and impact.
- Verify: Restart after a successful join. Inspect Computer Name and sign in as the HR user.

### Incorrect domain credentials

- Symptoms and causes: The account or password is rejected. You may be at a local prompt, typing the wrong prefix or using a password that has changed.
- Diagnose and resolve: On Other user check the keyboard layout and domain-qualified username or UPN. Verify the account status on DC01 through authorized support and use the approved recovery process if necessary.
- Verify: Sign in with the intended domain account and run `whoami`.

### Time synchronization and Kerberos

- Symptoms and causes: Authentication fails despite correct DNS. Kerberos, the Windows domain authentication protocol, is sensitive to clock skew. Host, guest and domain time sources may differ.
- Diagnose and resolve: Check actual UTC time, time zone and `w32tm /query /status`. Correct the legitimate time source for the domain and check that the client follows the domain hierarchy after joining. Avoid changing system time indiscriminately or loosening Kerberos policy.
- Verify: Compare time again and retry a fresh domain sign-in.

### User sign-in fails

- Symptoms and causes: First sign-in cannot contact the controller, password change is needed or an offline cached session behaves differently.
- Diagnose and resolve: Check Other user and domain context, controller discovery, time and account status. Confirm DC01 is online for the first sign-in or password change. Review relevant event logs before resetting the account.
- Verify: Reconnect, sign in and test a resource that needs live authorization.

### Account locked or disabled

- Symptoms and causes: An error indicates lockout or disabled status. Repeated lockouts can come from stored passwords or background tasks.
- Diagnose and resolve: Verify identity and authorization first. In ADUC inspect the Account tab and relevant permitted logs. Address repeated stale credentials before unlocking. Enable a disabled account only with approval.
- Verify: Confirm the expected account state, then sign in and check whether the issue recurs.

### Group membership not refreshed

- Symptoms and causes: ADUC shows the user in the group but access or whoami does not reflect membership in the existing session.
- Diagnose and resolve: Confirm spelling and membership within the proper domain, then sign out and sign in. If needed, close existing share connections by signing out before testing again.
- Verify: `whoami /groups` shows the intended group in the fresh session.

### Shared folder access denied

- Symptoms and causes: The share opens for administrators but not the expected department user. Membership, share permissions or NTFS permissions can cause denial.
- Diagnose and resolve: Check the exact UNC path (a Windows network path), active identity, fresh token, share permission and NTFS Effective Access. Correct the intended group or permission layer and keep administrators' access.
- Verify: Try the permitted share and a separate share that should remain denied.

### Incorrect inherited permissions

- Symptoms and causes: A user has access unexpectedly, or an entire subtree loses access after a change. Permissions may have propagated from a parent.
- Diagnose and resolve: Identify the inherited source in Security → Advanced. Compare before and after. Correct the narrowest applicable scope and preserve SYSTEM and administrator entries. Record and back up the prior permission state before changes.
- Verify: Review inheritance and run both permitted and denied standard-user tests.

### Group Policy not applying

- Symptoms and causes: The policy is missing from applied user settings, or the UI remains available. Possible causes include the wrong OU, disabled or missing link, filtering, stale session, conflicts or loss of DC connectivity.
- Diagnose and resolve: Confirm the HR user's OU, link and user policy status. In the affected session run gpupdate and gpresult. Use the GroupPolicy Operational log in Event Viewer to inspect errors. Check DNS and DC connectivity before changing any filtering.
- Verify: Confirm the GPO under applied user policies and check Control Panel or Settings. Verify a user outside HR is outside the demonstration policy's scope.

### Official documentation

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

## Glossary

### Directory and identity

- Active Directory Domain Services (AD DS): Microsoft directory service for Windows networks.
- Authentication: Verification of an identity. Authorization: Deciding what that identity may access.
- Domain controller (DC): Server running AD DS that provides directory and authentication services.
- Forest: Top-level AD structure and security boundary. Tree: Domains with a contiguous DNS naming hierarchy. Domain: A directory partition and administrative scope.
- Organizational Unit (OU): Container used to organize objects, delegate administration and target Group Policy.
- User Principal Name (UPN): Domain sign-in name with a DNS suffix. NetBIOS domain name: The short AD domain name used in older-style names such as AD\hr.user.
- Security group: Membership used to assign rights and permissions. Distribution group: An email distribution grouping.

### Networking and endpoints

- Domain Name System (DNS): Distributed naming service. A record: IPv4 address record. SRV record: Service location record. LDAP: Lightweight Directory Access Protocol.
- IPv4: Internet Protocol version 4. Subnet mask: Identifies the network and host portions of an IP address. DHCP: Dynamic Host Configuration Protocol. NAT: Network Address Translation, used for temporary outbound guest access here.
- Virtual machine (VM): Software-defined computer. ISO: Disk image often used as installation media. UEFI: Unified Extensible Firmware Interface. TPM: Trusted Platform Module. Secure Boot validates the boot chain.

### Administration

- Group Policy Object (GPO): Collection of settings that can be linked to a scope. Access token: Windows record of an identity and group memberships for a session.
- NTFS: New Technology File System. Share: Folder exposed over a network. UNC: Universal Naming Convention, used for paths such as \\DC01\HR.
- DSRM: Directory Services Restore Mode, used for approved recovery tasks. Kerberos: An authentication protocol used in AD.

### Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)

## Official Download Links

### Download safely

Get matching platform and architecture media directly from the publisher. Review applicable license terms before installing. If the publisher provides hashes or signatures, verify them before use. Store media outside the repository. Microsoft Windows Server Evaluation has time and activation requirements. Windows 11 Pro requires a legitimate license. Optional components may have separate terms.

### Official documentation

Reference links reviewed 2026-12-08.

- [Windows Server 2025 Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025)
- [Download Windows 11 from Microsoft](https://www.microsoft.com/software-download/windows11)
- [Windows 11 system and setup requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Activate Windows](https://support.microsoft.com/en-us/windows/activate-windows-c39005d4-95ee-b91e-b399-2820fda32227)
- [Hyper-V hardware requirements](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/host-hardware-requirements)
- [Oracle VirtualBox downloads](https://www.virtualbox.org/wiki/Downloads)
- [Oracle VirtualBox User Guide](https://download.virtualbox.org/virtualbox/7.2.8/UserManual.pdf)
- [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/)

## Lab Preparation Checklist

### Before setup

- [ ] Obtain authorization for the host and verify virtualization, CPU support, free disk and RAM.
- [ ] Download the official installers. Confirm Windows 11 licensing and server evaluation terms.
- [ ] Create two VMs and verify both adapters share the chosen private/internal network.
- [ ] Set CLIENT01 VM security requirements: UEFI, Secure Boot and virtual TPM 2.0.
- [ ] Plan short-lived outbound NAT for first setup, activation and updates. Use no bridge or port forwarding.
- [ ] Choose secure storage for unique lab passwords and DSRM credentials. Keep real data out of the lab.
- [ ] Confirm backup and recovery arrangements and know what is on any disk before using the installation wizard.

## Daily Learning Checklist

### Repeat for each lesson

- [ ] Read the objectives, prerequisites and approved poster.
- [ ] Confirm the previous lab state and identify the VM and account needed today.
- [ ] Perform only the authorized lab steps and record expected versus observed results.
- [ ] Investigate errors by layer before changing settings.
- [ ] Complete today's exercise and checklist before moving to the next day.
- [ ] Redact identifiers and credentials from any notes shared publicly.

## Final Lab Validation

### Lab evidence

- [ ] Two VMs use the same isolated network. No direct public DNS on CLIENT01.
- [ ] DC01 runs Windows Server 2025 Standard Evaluation with Desktop Experience.
- [ ] DC01 is at 192.168.50.10/24 and hosts DNS for ad.example.com, short domain AD.
- [ ] CLIENT01 is Windows 11 Pro at 192.168.50.20/24, preferred DNS 192.168.50.10, joined to ad.example.com.
- [ ] The A lookup and AD SRV query return the expected domain and service information.
- [ ] HR, Finance and IT contain their approved users and Global Security groups.
- [ ] HR domain sign-in succeeds. A fresh session shows matching group membership.
- [ ] The standard HR user can modify an HR share test file and cannot open Finance under the intended grants.
- [ ] HR - Restrict Control Panel is applied to the HR user and the restriction is observable.
- [ ] Client system identity, clock and policy checks were recorded; any temporary changes were restored.
