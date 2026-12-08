# Final Lab Validation

Prepared by Nisar Muhammad

## Lab evidence

- [ ] Two VMs use the same isolated network. No direct public DNS on CLIENT01.
- [ ] DC01 runs Windows Server 2025 Standard Evaluation with Desktop Experience.
- [ ] DC01 is at 192.168.50.10/24 and hosts DNS for ad.example.com, short domain AD.
- [ ] CLIENT01 is Windows 11 Pro at 192.168.50.20/24, preferred DNS 192.168.50.10, joined to ad.example.com.
- [ ] The A lookup and AD SRV query return the expected domain and service information.
- [ ] HR, Finance and IT contain their approved users and Global Security groups.
- [ ] HR domain sign-in succeeds. A fresh session shows matching group membership.
- [ ] The standard HR user can modify an HR share test file and cannot open Finance under the intended grants.
- [ ] HR - Restrict Control Panel is applied to the HR user and the restriction is observable.
- [ ] Client system identity, clock and policy checks were recorded; any temporary changes were restored.

[Course roadmap](../README.md#15-day-roadmap)
