# Day 05 — Install Windows Server

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_05_Install_Windows_Server.png)

## Learning objectives

Install Windows Server 2025 Standard Evaluation with Desktop Experience. Set the Windows computer name and isolated IPv4 address.

## Prerequisites

Day 04 completed. Use the official Windows Server 2025 Evaluation ISO and the DC01 VM, with its empty virtual disk. Use the Hyper-V VM Connection console or VirtualBox VM window.

## Concept and example

Windows Server is the operating system. Desktop Experience provides the graphical management interface. AD DS is a role installed later. Think of Windows Server as the building and AD DS as the service that will occupy it.

## Implementation walkthrough

1. With DC01 off, attach the server ISO to the virtual DVD drive. Start the VM and boot the ISO, pressing a key when prompted. Choose the language, regional format and keyboard. Choose Install Windows Server and the clean-install acknowledgment only for the empty lab disk.
2. On Select image choose Windows Server 2025 Standard Evaluation (Desktop Experience). Review and accept the applicable terms. Select the unallocated virtual disk of roughly 60 GB. Confirm the destination and install. After restart boot from the installed disk. If the installer starts over, eject the ISO or fix the boot order.
3. Set the built-in local Administrator password when prompted. Use a unique strong password and store it securely. Sign in as Administrator. In Hyper-V use the VM Connection Ctrl+Alt+Delete action when needed. In VirtualBox use the keyboard command in the VM window's Input menu.
4. The evaluation expires after 180 days and Microsoft requires internet activation within the first 10 days. While DC01 is still standalone, use the temporary outbound setup from Day 04. Verify the evaluation activation status, for example with `slmgr.vbs /xpr` from an administrative session. Apply updates and reboot if requested. Restore the lab adapter to the isolated network before configuring the static address or promoting the server.
5. On DC01 open Start → Server Manager → Local Server. Select Computer name, then Change in System Properties. Set DC01, confirm, and restart the VM. This renames Windows inside the VM.
6. Inside DC01 press Win + R and enter `ncpa.cpl`. Right-click the lab Ethernet adapter → Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties. Select Use the following IP address. Enter 192.168.50.10 and 255.255.255.0. Leave Default gateway blank. Leave DNS unset until Day 06. Select OK, then close the adapter properties. Use the VM console if network connectivity changes.

## Expected results and verification

Run `hostname` and `ipconfig /all` on DC01. Confirm DC01, IPv4 192.168.50.10, mask 255.255.255.0, a blank gateway and DHCP disabled for the lab adapter. DHCP means Dynamic Host Configuration Protocol, the service that can assign addresses automatically.

## Common mistakes and troubleshooting

A command prompt-only login often indicates that Server Core was installed. Review the edition in the VM and reinstall the correct image on the empty lab disk if necessary. If the IPv4 address is 169.254.x.x, check the lab adapter and reapply its static configuration. Activation requires legitimate media and the applicable license terms.

## Practical exercise

Record the expected and observed hostname and IPv4 settings. Verify that the host's own network configuration and other attached drives were untouched.

## Chapter completion checklist

- [ ] Windows Server Desktop Experience is installed on DC01.
- [ ] The Administrator account works and evaluation activation was checked.
- [ ] DC01 has the approved static address on the isolated switch.

## Official documentation

Reference links reviewed 2026-12-08.

- [Windows Server hardware requirements](https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements)
- [Install Windows Server from installation media](https://learn.microsoft.com/en-us/windows-server/get-started/install-windows-server)
- [Windows Server 2025 Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025)
- [Rename servers and configure static IPv4](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/core-network-guide)
- [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
