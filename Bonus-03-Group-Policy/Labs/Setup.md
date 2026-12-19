# Lab setup and prerequisites

### Required VMs and accounts
Use an isolated virtual switch with no live-network bridge. Install Windows Server 2025 on DC01 (192.168.50.10/24) and Windows 11 Pro or Enterprise on CLIENT01 (192.168.50.20/24). Join ad.example.com using DC01 for DNS. FS01 (192.168.50.40/24) is the optional domain-joined server for shares, MSI and printer labs. Use an authorized lab administrator, a standard pilot user and a control user.

### Prepare the directory and tools
1. Follow the Active Directory guide for forest setup and domain join. Confirm DNS and time. Day 15 supplies the SRV check.
2. Create Pilot PCs and Pilot Users OUs at the domain root. Move CLIENT01 and the pilot user into the corresponding OUs. Leave DC01 in Domain Controllers and the control user outside the pilot OU and group.
3. Create Lab Pilot Users as a security group and add the pilot user. On FS01, share the lab Finance folder as `\\FS01\Finance` and grant the pilot group the intended SMB and NTFS access. Verify with both users before configuring a drive-map preference.
4. Install GPMC and the GroupPolicy module on the management system. Use Windows PowerShell 5.1. The default password policy example also needs the ActiveDirectory module. Create C:\Lab on systems that write reports.

### Related learning and safety
Use Networking Days 06-11 for addressing and infrastructure protocols, DNS Days 04, 08 and 10 for AD DNS, and the DHCP guide for an optional isolated DHCP exercise. Record GPO and link baselines and retain console access. Keep credentials and reports private. New-GPO and New-GPLink make lab changes, Backup-GPO writes backups, and gpupdate reapplies policy. Get-* inventory commands read configuration unless they explicitly write a report.
