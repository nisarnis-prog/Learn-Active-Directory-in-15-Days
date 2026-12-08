# Day 04 — Build Your Own AD Lab

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_04_Build_Your_Own_AD_Lab.png)

## Learning objectives

Build two supported virtual machines and connect them to a dedicated isolated network.

## Prerequisites

A compatible physical host with hardware virtualization, 16 GB RAM recommended and 120–150 GB free SSD space recommended, plus space for installers, updates and any supported checkpoints. SSD means solid-state drive. Confirm host OS and CPU support. Steps in this course assume a compatible x64 host and matching x64 ISO images. An ISO is a disk image used as installation media.

## Concept and example

A virtual machine (VM) behaves like a computer with its own operating system, disk and network adapter. A virtual switch connects VMs like an office network switch. Use one private network to let Demo Company's two VMs communicate without bridging them to your real network. The name shown in the hypervisor labels a VM. The Windows computer name is set independently inside its guest operating system.

## Implementation walkthrough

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

## Expected results and verification

Two VM entries have the approved RAM and disk settings. Their network selectors match. CLIENT01 has supported UEFI, Secure Boot and virtual TPM 2.0. The VMs are prepared for setup without any external bridge or incoming port forwarding.

## Common mistakes and troubleshooting

Two identically named VMs can still have different switch names. Hyper-V Internal and VirtualBox Internal Network are different isolation models. Use Hyper-V Private for this lab. If a guest is slow or installation runs out of space, free host capacity or allocate more space within supported settings. Do not bypass guest requirements.

## Practical exercise

Record both VM resource allocations and the private network name. Explain when outbound NAT is needed and demonstrate, from VM settings, that both machines return to isolation.

## Chapter completion checklist

- [ ] Host meets virtualization and capacity requirements.
- [ ] Both VMs use the same isolated network and official media.
- [ ] Windows 11 virtual security hardware is enabled.

## Official documentation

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

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
