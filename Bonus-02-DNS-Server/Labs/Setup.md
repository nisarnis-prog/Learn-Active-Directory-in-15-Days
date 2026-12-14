# Before You Begin and lab topology

Prepared by Nisar Muhammad   ·   @nisarmohammed

[Course home](../README.md) · [Complete guide](../Guides/Guide.md)

## Before You Begin

> Choose a route. You can learn DNS without joining a domain or running a DHCP server.

### Starting independently

Read Days 01–04 with no machines running. For Days 05–07 and 10, start with two installed Windows Server 2025 Desktop Experience guests and one Windows 11 Pro guest. Use local administrator accounts. A practical allocation per guest is 2 virtual CPUs, 4 GB RAM and 80 GB disk. For Windows 11 use a supported processor, Secure Boot and virtual TPM 2.0. Allow extra memory and storage for the host. One server suffices through the basic Day 06 labs. A virtual machine (VM) is a computer running inside another computer.

[AD Day 04 · Build Your Own AD Lab · p. 10](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=10)

[AD Day 05 · Install Windows Server · p. 13](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=13)

Use those lessons only for missing prerequisites. Substitute the practice names on the next page. Stop before promotion. Day 08 and the directory inspections in Day 09 are optional on this route.

### Returning with the domain lab

Keep the original machines intact. Use separate guests for the practice network. For Day 08 you need the existing controller and a member PC. These links cover the prerequisites once.

[AD Day 06 · Install Active Directory · p. 16](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=16)

[AD Day 07 · Understanding DNS · p. 19](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=19)

[AD Day 11 · Join a Computer to the Domain · p. 28](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Guides/Active_Directory_15_Days_Complete_Beginners_Guide.pdf#page=28)

### If CLIENT01 receives an automatic address

[DHCP Chapter 08 · DHCP options and DNS integration · p. 8](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=8)

[DHCP Chapter 09 · Configure and test Windows clients · p. 9](https://raw.githubusercontent.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/main/Bonus-01-DHCP-Server/Guides/DHCP_Server_Complete_Beginners_Guide.pdf#page=9)

Keep its lease. Skip DHCP setup entirely for the standalone route.

> Read the diagram, predict the result, then run one method. Check before continuing. Results are expectations for isolated labs, never captured runs. Select Contents on any page to return.

## Two networks, one address plan

> A switch connects guests. A private switch has no external adapter. Reusing a subnet is safe here only because no packet can cross between the two switches.

**DNS-PRIVATE · DNS01 · .30 · TEST01 · .50 · DNS02 · .31**

**Existing AD lab · DC01 · .10 · CLIENT01 · .20 or lease**

These are separate switch membership diagrams. No router joins them. Every address below starts with 192.168.50. All machines use mask 255.255.255.0 (/24), a blank default gateway and no alternate DNS. The gateway would send traffic outside the subnet.

| Machine | System | IPv4 ending | DNS ending |
|---|---|---|---|
| DNS01 | Server 2025 | .30 | .30 |
| DNS02 | Server 2025 | .31 | .31 |
| TEST01 | Windows 11 Pro | .50 | .30 |
| DC01 | Server 2025 | .10 | .10 |
| CLIENT01 | Windows 11 Pro | .20 or lease | .10 |

### Check isolation before powering on

1. In Hyper-V Manager select the host > Virtual Switch Manager > New virtual network switch > Private > Create Virtual Switch. Name it DNS-PRIVATE and select OK. Reuse it if already present.

2. For each powered-off practice guest open Settings > Network Adapter > Virtual switch > DNS-PRIVATE > Apply > OK. Check for a single adapter. Keep the existing AD switch separate. Never bridge, route or enable internet sharing between them.

3. Practice guests stay in a workgroup. DNS01 hosts office.test and DNS02 hosts branch.test and partner.test. FS01 (.40) is a reserved example record only. No VM, file share or web service is implied.

> Only DC01 and CLIENT01 belong to ad.example.com. If switches overlap, a client can reach the wrong DNS or DHCP service. Disconnect and correct the switch before testing.

[Networking guide · review IPv4 addressing and subnet masks](https://github.com/nisarnis-prog/Learn-Networking-from-Scratch-in-15-Days)
