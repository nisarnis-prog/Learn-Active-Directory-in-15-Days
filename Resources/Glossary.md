# Glossary

Prepared by Nisar Muhammad

## Directory and identity

- Active Directory Domain Services (AD DS): Microsoft directory service for Windows networks.
- Authentication: Verification of an identity. Authorization: Deciding what that identity may access.
- Domain controller (DC): Server running AD DS that provides directory and authentication services.
- Forest: Top-level AD structure and security boundary. Tree: Domains with a contiguous DNS naming hierarchy. Domain: A directory partition and administrative scope.
- Organizational Unit (OU): Container used to organize objects, delegate administration and target Group Policy.
- User Principal Name (UPN): Domain sign-in name with a DNS suffix. NetBIOS domain name: The short AD domain name used in older-style names such as AD\hr.user.
- Security group: Membership used to assign rights and permissions. Distribution group: An email distribution grouping.

## Networking and endpoints

- Domain Name System (DNS): Distributed naming service. A record: IPv4 address record. SRV record: Service location record. LDAP: Lightweight Directory Access Protocol.
- IPv4: Internet Protocol version 4. Subnet mask: Identifies the network and host portions of an IP address. DHCP: Dynamic Host Configuration Protocol. NAT: Network Address Translation, used for temporary outbound guest access here.
- Virtual machine (VM): Software-defined computer. ISO: Disk image often used as installation media. UEFI: Unified Extensible Firmware Interface. TPM: Trusted Platform Module. Secure Boot validates the boot chain.

## Administration

- Group Policy Object (GPO): Collection of settings that can be linked to a scope. Access token: Windows record of an identity and group memberships for a session.
- NTFS: New Technology File System. Share: Folder exposed over a network. UNC: Universal Naming Convention, used for paths such as \\DC01\HR.
- DSRM: Directory Services Restore Mode, used for approved recovery tasks. Kerberos: An authentication protocol used in AD.

## Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)

[Course roadmap](../README.md#15-day-roadmap)
