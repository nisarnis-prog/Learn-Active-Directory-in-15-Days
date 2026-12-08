# Lab safety

Prepared by Nisar Muhammad

- Use the same isolated Hyper-V Private Switch or VirtualBox Internal Network on the two approved VMs. Do not connect this directory to a production network or expose Active Directory, DNS or SMB services to the public internet.
- Where setup, evaluation activation and updates require internet access, use short-lived outbound NAT before promotion where possible. Use no forwarding or bridging. Return the guest to the isolated network and verify its lab adapter and DNS. Keep normal endpoint protections enabled.
- Use only systems and data you are authorized to use. The lab uses fictional users and documents. Do not import organizational directory data, internal screenshots or secrets.
- Use unique strong passwords. Store the Directory Services Restore Mode credential separately and restrict access to it. Never include real credentials, tokens or recovery identifiers in notes, screenshots or reports.
- Use least privilege. Work with a test standard user when checking access. Verify identity and authorization for resets, account status changes and permissions.
- Back up first and confirm recovery procedures. For Windows Server prefer a tested system-state backup when relevant. Use only supported VM checkpoint and recovery procedures. A checkpoint is not a substitute for backup. Avoid reverting a promoted domain controller in isolation from other domain state. Check hypervisor Generation ID support and Microsoft's virtualized DC guidance.
- Keep administrator and SYSTEM access when testing shares. Inspect both layers and inheritance before changing broad grants. Test permitted and denied cases with a regular account.
- Scope demonstration policy to the HR OU. Confirm the user scope and rollback path. Verify with an intended test user before applying policy or permissions anywhere else.
- Avoid destructive troubleshooting. Capture error details and test one layer at a time before changing configuration.

[Virtualized domain controller guidance](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/virtualized-domain-controller-deployment-and-configuration) · [Disclaimer](DISCLAIMER.md)
