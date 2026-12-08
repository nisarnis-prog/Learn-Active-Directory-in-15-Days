# Day 07 — Understanding DNS

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_07_Understanding_DNS.png)

## Learning objectives

Explain name and service lookup. Prepare CLIENT01, point it at DC01 for DNS and verify the records AD DS needs.

## Prerequisites

DC01 is a running controller hosting DNS. CLIENT01 is attached to the same private/internal network after any temporary setup connectivity. Use authorized local administrator rights on CLIENT01 to change settings.

## Concept and example

DNS maps names to information. An A record maps a name to an IPv4 address. A Service (SRV) record tells a computer where a service is provided, including the target server and port. For AD, the client asks DNS which server offers a service it needs, and then contacts the controller identified in the answer. Think of finding the person responsible for a task before calling their extension.

## Implementation walkthrough

1. If CLIENT01 is empty, attach the official Windows 11 ISO and boot it. Select regional and keyboard options and install Windows 11 Pro to the empty client virtual disk. Follow Day 04 for supported network setup and account requirements, activate with a legitimate license, then update Windows. Return the VM's single adapter to the same isolated virtual switch as DC01.
2. Inside CLIENT01 open Settings → System → About → Rename this PC. Enter CLIENT01 and restart. The Windows computer name is separate from the hypervisor VM name. Verify with `hostname`.
3. On CLIENT01 run `ncpa.cpl`, open the lab Ethernet adapter's Properties, then Internet Protocol Version 4 (TCP/IPv4) → Properties. Enter 192.168.50.20 with subnet mask 255.255.255.0. Leave gateway blank. Set Preferred DNS to 192.168.50.10 and leave Alternate DNS blank. Apply and confirm with `ipconfig /all`.
4. In CLIENT01 Command Prompt run both queries shown below. The first tests domain name resolution. The second asks for SRV records for directory services on domain controllers. An answer should identify dc01.ad.example.com as the target. Lightweight Directory Access Protocol (LDAP) is used for directory access.
5. If results are unexpected, ask DNS directly with `nslookup ad.example.com 192.168.50.10`. Confirm the correct network and interface settings on both machines. Use DNS Manager on DC01 to confirm the records exist. A DNS display of Unknown for the server may mean a missing reverse record, and does not alone mean the forward lookup failed.

## Commands on CLIENT01

    hostname
    ipconfig /all
    nslookup ad.example.com
    nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.example.com

## Expected results and verification

CLIENT01 shows 192.168.50.20/24 and DNS 192.168.50.10. The A query should include 192.168.50.10 in this one-controller lab. The SRV answer should identify DC01. CLIENT01 is still in its workgroup at the end of this lesson.

## Common mistakes and troubleshooting

Typing a public DNS server into the client makes AD discovery unreliable or impossible. If requests time out, compare the switch names, guest IPs, and the DNS service on DC01. A ping failure alone can reflect firewall behavior, so verify the service with a DNS query.

## Practical exercise

Write down the A result and the SRV target, then explain why those answers provide different information.

## Chapter completion checklist

- [ ] Windows 11 Pro was installed and Windows was renamed CLIENT01.
- [ ] IP, subnet and AD DNS are correct.
- [ ] A and SRV lookups provide the expected targets.

## Official documentation

Reference links reviewed 2026-12-08.

- [Windows 11 VM requirements](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements)
- [Windows 11 system and setup requirements](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- [Rename servers and configure static IPv4](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/core-network-guide)
- [Preferred DNS client settings](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings)
- [Verify AD DNS SRV records](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
