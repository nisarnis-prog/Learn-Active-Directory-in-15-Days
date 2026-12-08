# Learn DHCP Server

## Complete Beginner's Guide

**Daily Tech Learning - Active Directory Bonus 01**

From Zero Knowledge to Hands-on Practice

Prepared by **Nisar Muhammad**

Instagram: [@nisarmohammed](https://www.instagram.com/nisarmohammed/)

---

## Free Study Guide

| Information | Details |
|---|---|
| Version | v1.1.0 |
| Publication date | 8 December 2026 |
| Pages | 25 |
| Chapters | 23 |
| Troubleshooting scenarios | 16 |
| Server | Windows Server 2025 |
| Client | Windows 11 Pro |

### Study resources

**[Start 10-Lesson Visual Learning Guide](Guides/DHCP_10_Lesson_Visual_Learning_Guide.md)**


- [Read PDF Online](Guides/DHCP_Server_Complete_Beginners_Guide.pdf)
- [Download Free PDF](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf)
- [Complete Markdown Guide](Guides/DHCP_Server_Complete_Beginners_Guide.md)
- [PowerShell Command Reference](Guides/DHCP_Command_Reference.md)
- [Lab Validation Checklist](Guides/DHCP_Lab_Validation_Checklist.md)
- [Troubleshooting Reference](Guides/DHCP_Troubleshooting_Reference.md)

---

## Complete Learning Roadmap

1. Introduction to DHCP
2. Static IP vs Dynamic IP
3. DORA process, DHCP messages and UDP ports
4. Lab prerequisites and network architecture
5. Install DHCP Server on Windows Server 2025
6. Authorize DHCP in Active Directory
7. Create and configure DHCP scopes
8. DHCP options and DNS integration
9. Configure and test Windows clients
10. DHCP reservations, exclusions and lease management
11. Lease renewal, rebinding, T1 and T2
12. DHCP relay and multiple VLANs
13. Managing multiple DHCP scopes
14. DHCP failover and high availability
15. Secure DNS dynamic updates
16. DHCP backup and restoration
17. DHCP server migration
18. PowerShell administration
19. Real-world troubleshooting scenarios
20. Production security and best practices
21. Final practical lab and validation checklist
22. Command reference and glossary
23. Official Microsoft documentation references

---

## Hands-on Lab

This guide continues the lab created in the original
Learn Active Directory in 15 Days study guide.

| Configuration | Value |
|---|---|
| Domain | ad.example.com |
| Domain Controller | DC01 |
| Client | CLIENT01 |
| DHCP Server | 192.168.50.10 |
| Network | 192.168.50.0/24 |
| DHCP Pool | 192.168.50.100 - 192.168.50.200 |
| Exclusions | 192.168.50.190 - 192.168.50.200 |
| Reservation | 192.168.50.150 |
| Lease Duration | 8 days |
| DNS Server | 192.168.50.10 |
| Default Gateway | None - isolated lab |

Advanced exercises involving relay, multiple VLANs,
failover, recovery and migration require additional
isolated lab infrastructure.

---

## Visual Learning — 10 Lessons on One Page

**[START THE SCROLLABLE DHCP VISUAL LEARNING GUIDE](Guides/DHCP_10_Lesson_Visual_Learning_Guide.md)**

See all 10 approved educational posters with explanations, hands-on exercises, command examples and verification steps on one page. The final CTA poster is available at the end of the guide.

---

## Who is this guide for?

- IT students and fresh graduates
- IT Support and Helpdesk professionals
- Junior System Administrators
- Active Directory beginners
- Professionals developing Windows Server skills

## Technical Verification and Safety

The guide is intended for isolated educational lab environments.

Procedures and expected results are documentation-based.
Illustrative command outputs are not captured live lab results.

The procedures have not been independently executed in a live
Windows Server 2025 lab for this edition.

Do not deploy DHCP into an existing production network without
authorization, network planning, change control, backups and
a tested recovery plan.

## Active Directory Interview Preparation

A separate comprehensive Active Directory interview preparation
resource is planned for the wider learning series.

## Continue Learning

- [Learn Active Directory in 15 Days](../README.md)
- [Follow Nisar Muhammad on Instagram](https://www.instagram.com/nisarmohammed/)

## License

The parent repository's license and applicable safety notices
apply to this learning resource.

---

Prepared by **Nisar Muhammad**

Daily Tech Learning | Learn. Practice. Grow.