# Day 06 — Install Active Directory

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_06_Install_Active_Directory.png)

## Learning objectives

Install the AD DS role, then promote DC01. Create the first forest and domain, install DNS, and verify the resulting controller.

## Prerequisites

DC01 is updated and isolated, with the server address 192.168.50.10/24 configured. Sign in to the VM with the appropriate local administrator account. A forest is the top-level structure in AD DS.

## Concept and example

Installing the AD DS role places the required software on Windows Server. Promotion configures the role to run as a domain controller. Demo Company will create a new forest with its first domain, ad.example.com. The name uses a reserved documentation namespace and is intended for this isolated course. In production use a properly planned namespace under a DNS name the organization controls.

## Implementation walkthrough

1. Open Server Manager → Manage → Add Roles and Features. Choose Role-based or feature-based installation and select DC01. In Server Roles select Active Directory Domain Services, accept Add Features for the requested management tools, then continue through Confirmation and choose Install.
2. After installation select the Server Manager notification flag → Promote this server to a domain controller. In Deployment Configuration choose Add a new forest. For Root domain name enter `ad.example.com`. Continue to Domain Controller Options.
3. Leave DNS Server selected and keep Global Catalog selected for the first controller. Use supported functional levels. A functional level controls compatibility and feature availability. With this single Windows Server 2025 controller, keep a supported wizard selection appropriate for the lab. Enter a strong, unique Directory Services Restore Mode (DSRM) password and confirm it. DSRM is a recovery mode for servicing the directory when AD DS is offline. Store that secret separately from normal sign-in credentials.
4. Continue through DNS Options. In this lab there is no parent DNS zone to delegate from, so a delegation warning can be expected. Review other warnings before continuing. Under Additional Options confirm the short NetBIOS domain name is `AD`. Keep the default database, log and SYSVOL locations for this lab. SYSVOL contains domain files used by features such as Group Policy.
5. Review Options → Prerequisites Check. Resolve blocking errors, then select Install. Let the VM restart. Sign in with the appropriate administrative domain context. On the first controller you can use `AD\Administrator` for deployment tasks. Use standard accounts for ordinary work.
6. Open `ncpa.cpl` → lab adapter Properties → IPv4 Properties. Set Preferred DNS server to 192.168.50.10. Leave gateway and alternate DNS blank. Recheck with `ipconfig /all`. Run `dsa.msc` to see the domain. Run `dnsmgmt.msc` to open DNS Manager and look for Forward Lookup Zones, including ad.example.com and its AD service records.

## Expected results and verification

DC01 becomes the first domain controller for ad.example.com. In an elevated session, `dcdiag` can help check controller health. Domain discovery from DC01 using `nltest /dsgetdc:ad.example.com` should identify DC01. If a check reports irrelevant internet resolution failures, investigate the context and verify internal service records independently.

## Common mistakes and troubleshooting

Installing the role alone leaves the server unpromoted. Avoid using a public resolver in the DC's adapter settings. A missing DNS Server selection or failed promotion needs correction before the client lesson. Record the actual prerequisite errors and address each instead of skipping checks.

## Practical exercise

Explain the difference between adding the role and promotion. Verify the domain name, short name and DNS address, and note where recovery credentials are stored without recording the password.

## Chapter completion checklist

- [ ] AD DS role installed and promotion completed.
- [ ] Domain ad.example.com, short name AD and DNS 192.168.50.10 verified.
- [ ] DSRM secret stored securely.

## Official documentation

Reference links reviewed 2026-12-08.

- [Install and deploy AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [AD DS Configuration Wizard pages](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/ad-ds-installation-and-removal-wizard-page-descriptions)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [IANA example domains](https://www.iana.org/help/example-domains)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
