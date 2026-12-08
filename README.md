# Learn Active Directory in 15 Days

**Complete Beginner's Guide · From Zero Knowledge to Hands-on Practice**

Prepared by Nisar Muhammad · [@nisarmohammed](https://www.instagram.com/nisarmohammed/)

# 📘 FREE COMPLETE BEGINNER'S GUIDE

## 51-Page Illustrated Step-by-Step Practical Guide

Start from zero and learn Active Directory by building and testing your own isolated virtual lab. Follow the illustrated steps from Windows setup through your first domain, domain join, file shares, and Group Policy.

<table>
  <tr>
    <td align="center"><h3><a href="https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/blob/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf">READ PDF ONLINE</a></h3></td>
    <td align="center"><h3><a href="https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/releases/download/v1.0.0/Active_Directory_15_Days_Complete_Beginners_Guide.pdf">DOWNLOAD FREE PDF</a></h3></td>
  </tr>
</table>

GitHub’s PDF preview may show an error. If it does, use **Download Free PDF** above or read the Markdown edition below.

<a href="https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/blob/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf"><img src="Guides/Beginner_Guide_Cover.png" width="228" alt="Cover of Learn Active Directory in 15 Days, Complete Beginner’s Guide"></a>

**[READ THE COMPLETE MARKDOWN GUIDE](Guides/Active_Directory_15_Days_Complete_Beginners_Guide.md)**

### What’s inside the guide

- **Build your own Active Directory lab** with Windows Server 2025 and Windows 11 Pro. Follow the installation and configuration steps for Hyper-V or VirtualBox.
- **Configure Active Directory and DNS.** Create organizational units, users, and security groups, then join a Windows computer to the domain.
- **Set shared folder and NTFS permissions** and configure and verify Group Policy.
- **Follow the complete 15-day learning roadmap**, with a practical exercise in each chapter, troubleshooting scenarios with diagnostic and resolution steps, and a command reference.

The lab uses the reserved documentation domain ad.example.com. Windows interfaces are simplified teaching illustrations. Examples show expected results.

## Who this is for

IT students, graduates, helpdesk and desktop support professionals, career switchers and aspiring system administrators. The first three lessons require no server, domain or virtualization experience.

## What you will learn

- Explain Windows workgroups, domains, controllers and DNS.
- Install and prepare two VMs, then build a working lab domain.
- Create organizational units, domain users and security groups.
- Join a Windows computer, test shared folder permissions and verify a Group Policy.
- Use a small set of commands to investigate sign-in, DNS and policy problems.

## Requirements and lab architecture

Use a compatible x64 host with hardware virtualization, roughly 16 GB RAM, 120–150 GB free SSD space plus working room, and either Hyper-V or Oracle VirtualBox. Obtain [official Windows media and licensing information](Resources/Official_Download_Links.md). The Windows Server 2025 evaluation and a legitimately licensed Windows 11 Pro VM follow the same isolated virtual network throughout the course.

| Machine | Role | Lab IPv4 | Preferred DNS after deployment |
|---|---|---|---|
| DC01 | Windows Server 2025 Standard Evaluation with Desktop Experience, AD DS and DNS | 192.168.50.10 | 192.168.50.10 |
| CLIENT01 | Windows 11 Pro | 192.168.50.20 | 192.168.50.10 |

Use subnet mask 255.255.255.0 with a blank gateway. Both VMs use one Hyper-V Private Switch or VirtualBox Internal Network. The course uses ad.example.com with the short name AD. See the [lab configuration](Resources/Lab_Configuration.md) for exact values and the [lab preparation checklist](Checklists/Lab_Preparation_Checklist.md) before installing anything.

## How to follow the course

1. Choose **Code → Download ZIP** at the top of this repository and extract it, or clone it using the command below.
2. Start with Day 01. Read each poster and lesson, then complete the exercise and verification before proceeding.
3. Keep the guide and troubleshooting table open while you work. Use the final validation checklist to confirm the course outcomes.

~~~bash
git clone https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days.git
~~~

## 15-day roadmap

| Day | Lesson | Approved poster |
|---|---|---|
| Day 01 | [What is Active Directory?](Lessons/Day_01_What_Is_Active_Directory.md) | [PNG](Posters/Day_01_What_Is_Active_Directory.png) |
| Day 02 | [Workgroup vs Domain](Lessons/Day_02_Workgroup_vs_Domain.md) | [PNG](Posters/Day_02_Workgroup_vs_Domain.png) |
| Day 03 | [What is a Domain Controller?](Lessons/Day_03_What_Is_A_Domain_Controller.md) | [PNG](Posters/Day_03_What_Is_A_Domain_Controller.png) |
| Day 04 | [Build Your Own AD Lab](Lessons/Day_04_Build_Your_Own_AD_Lab.md) | [PNG](Posters/Day_04_Build_Your_Own_AD_Lab.png) |
| Day 05 | [Install Windows Server](Lessons/Day_05_Install_Windows_Server.md) | [PNG](Posters/Day_05_Install_Windows_Server.png) |
| Day 06 | [Install Active Directory](Lessons/Day_06_Install_Active_Directory.md) | [PNG](Posters/Day_06_Install_Active_Directory.png) |
| Day 07 | [Understanding DNS](Lessons/Day_07_Understanding_DNS.md) | [PNG](Posters/Day_07_Understanding_DNS.png) |
| Day 08 | [Active Directory Structure](Lessons/Day_08_Active_Directory_Structure.md) | [PNG](Posters/Day_08_Active_Directory_Structure.png) |
| Day 09 | [Create Your First OU](Lessons/Day_09_Create_Your_First_OU.md) | [PNG](Posters/Day_09_Create_Your_First_OU.png) |
| Day 10 | [Create Your First AD User](Lessons/Day_10_Create_Your_First_AD_User.md) | [PNG](Posters/Day_10_Create_Your_First_AD_User.png) |
| Day 11 | [Join a Computer to the Domain](Lessons/Day_11_Join_A_Computer_To_The_Domain.md) | [PNG](Posters/Day_11_Join_A_Computer_To_The_Domain.png) |
| Day 12 | [Active Directory Groups](Lessons/Day_12_Active_Directory_Groups.md) | [PNG](Posters/Day_12_Active_Directory_Groups.png) |
| Day 13 | [Shared Folder Permissions](Lessons/Day_13_Shared_Folder_Permissions.md) | [PNG](Posters/Day_13_Shared_Folder_Permissions.png) |
| Day 14 | [Create Your First Group Policy](Lessons/Day_14_Create_Your_First_Group_Policy.md) | [PNG](Posters/Day_14_Create_Your_First_Group_Policy.png) |
| Day 15 | [Daily AD Administration](Lessons/Day_15_Daily_AD_Administration.md) | [PNG](Posters/Day_15_Daily_AD_Administration.png) |

## Help and reference

- [Troubleshooting guide](Resources/Troubleshooting_Guide.md)
- [Command reference](Resources/Command_Reference.md) and [glossary](Resources/Glossary.md)
- [Daily learning checklist](Checklists/Daily_Learning_Checklist.md) and [final lab validation](Checklists/Final_Lab_Validation.md)
- [Microsoft Learn AD DS overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services) and [official installation guidance](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)

## Safety and rights

Use an isolated lab with no production data. Never publish passwords or expose directory services to the public internet. Review the [safety guidance](SAFETY.md) and [educational disclaimer](DISCLAIMER.md) before proceeding. Procedures were reviewed against official documentation. Live VM execution was not performed.

Original educational documentation and posters are available under [Creative Commons Attribution 4.0 International](LICENSE). Credit Nisar Muhammad, link to the license and indicate changes when redistributing. Review [third-party notices](THIRD_PARTY_NOTICES.md) and [security reporting](SECURITY.md).

<!-- DHCP-BONUS-START -->

---

## Bonus 01 - Learn DHCP Server

![Status](https://img.shields.io/badge/Status-Available-brightgreen)
![Version](https://img.shields.io/badge/Version-v1.1.0-blue)
![Cost](https://img.shields.io/badge/Cost-Free-brightgreen)

### DHCP Server - Complete Beginner's Guide

Continue your Active Directory learning journey with a practical,
step-by-step guide to Windows Server 2025 DHCP administration.

**The complete DHCP study guide is now available for free.**

| Guide details | Information |
|---|---|
| Version | v1.1.0 |
| Pages | 25 |
| Chapters | 23 |
| Troubleshooting scenarios | 16 |
| Educational posters | 10 + final CTA |
| Server | Windows Server 2025 |
| Client | Windows 11 Pro |

### Free learning resources

- [Read PDF Online](Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf)
- [Download Free PDF](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf)
- [Complete Markdown Guide](Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.md)
- [PowerShell Command Reference](Bonus-01-DHCP-Server/Guides/DHCP_Command_Reference.md)
- [Lab Validation Checklist](Bonus-01-DHCP-Server/Guides/DHCP_Lab_Validation_Checklist.md)
- [Troubleshooting Reference](Bonus-01-DHCP-Server/Guides/DHCP_Troubleshooting_Reference.md)
- [All DHCP Lesson Posters](Bonus-01-DHCP-Server/Posters)
- [Explore the Complete DHCP Learning Section](Bonus-01-DHCP-Server/README.md)

### What you will learn

- DHCP fundamentals and the DORA process
- Static vs. dynamic IP addressing
- DHCP Server installation and configuration
- DHCP authorization in Active Directory
- IPv4 scopes, exclusions and reservations
- DHCP options and DNS integration
- Client configuration and lease management
- DHCP relay and multiple VLANs
- DHCP failover and high availability
- Secure DNS dynamic updates
- DHCP backup, restoration and migration
- PowerShell administration
- Real-world troubleshooting
- Production security and best practices

### Hands-on practical lab

This bonus continues the original Active Directory lab using
DC01, CLIENT01 and the ad.example.com domain.

Advanced exercises require additional isolated lab infrastructure.

Procedures were reviewed against official documentation.
Live Windows Server lab execution was not performed.

### Upcoming learning resources

Comprehensive Active Directory Interview Preparation will be
published separately as part of this learning series.

Prepared by **Nisar Muhammad**

[Follow on Instagram](https://www.instagram.com/nisarmohammed/)

<!-- DHCP-BONUS-END -->
