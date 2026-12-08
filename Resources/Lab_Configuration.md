# Lab Configuration

Prepared by Nisar Muhammad

## Host and virtual machines

- Host: compatible x64 system, virtualization enabled, 16 GB RAM and 120–150 GB free SSD recommended. Allow extra space for media, updates and supported checkpoints.
- DC01: Windows Server 2025 Standard Evaluation with Desktop Experience, 2 virtual CPUs, 4 GB RAM, 60 GB virtual disk.
- CLIENT01: Windows 11 Pro, 2 virtual CPUs, 4 GB RAM, at least 64 GB virtual disk, Generation 2 on Hyper-V or supported UEFI in VirtualBox, Secure Boot and virtual TPM 2.0.
- Set the VM label and the separate Windows computer name to the approved names.

## Isolated network

- Use the same Hyper-V Private Switch or VirtualBox Internal Network on both VMs. Network 192.168.50.0/24, subnet mask 255.255.255.0 and no default gateway.
- DC01: IPv4 192.168.50.10. Set preferred DNS to 192.168.50.10 after installing AD DS and DNS.
- CLIENT01: IPv4 192.168.50.20 and preferred DNS 192.168.50.10. Leave alternate DNS blank.
- Use temporary outbound NAT for initial Windows setup, activation and updates. Restore the lab network before setting static IPs. Use no bridging, port forwarding or client public DNS.

## Domain and directory objects

- Forest and domain: ad.example.com. NetBIOS (short domain name): AD. Domain controller and DNS service: DC01.
- HR: Demo HR (`hr.user@ad.example.com`) in HR_Users.
- Finance: Demo Finance (`finance.user@ad.example.com`) in Finance_Users.
- IT: Demo IT (`it.user@ad.example.com`) in IT_Users.
- All three groups use Global scope and Security type. Each user and group is created in the matching OU.

## Shares and policy

- Share C:\LabShares\HR as HR, C:\LabShares\Finance as Finance and C:\LabShares\IT as IT. Give each group Share Change + Read and NTFS Modify. Preserve Admin and SYSTEM access.
- HR - Restrict Control Panel is a user GPO linked to HR only. The policy is Prohibit access to Control Panel and PC settings.
- ad.example.com is reserved for examples. In production use a namespace the organization owns and a separate file server.

## Official documentation

Reference links reviewed 2026-12-08.

- [IANA example domains](https://www.iana.org/help/example-domains)
- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Hyper-V networking and private switches](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/plan-hyper-v-networking-in-windows-server)
- [Oracle VirtualBox User Guide](https://download.virtualbox.org/virtualbox/7.2.8/UserManual.pdf)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)

[Course roadmap](../README.md#15-day-roadmap)
