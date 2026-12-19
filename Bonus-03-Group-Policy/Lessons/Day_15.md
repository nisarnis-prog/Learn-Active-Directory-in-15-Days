# Day 15 | Group Policy Troubleshooting

Start with the affected account, computer, expected setting and time. A GPO can fail through discovery, network access, targeting, replication or extension processing. A processed GPO can also lose precedence or require a new sign-in or restart.

### Practical lab
1. Verify CLIENT01 uses 192.168.50.10 for lab DNS and resolves the domain controller's SRV records.
2. Confirm account placement and enabled links. Check Read/Apply, WMI, block inheritance and Enforced.
3. On CLIENT01 refresh intentionally and export gpresult HTML from the affected session, elevating for computer data.
4. In Event Viewer inspect Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational and correlate the activity with the failing refresh.

### Commands
```powershell
Resolve-DnsName -Type SRV '_ldap._tcp.dc._msdcs.ad.example.com'
gpresult /r
gpresult /h C:\Lab\gp-result.html
```

### Verify and recover
Use gpupdate /force only when ready for a reprocessing attempt. Use rsop.msc for a local view and prefer gpresult HTML for broader diagnostic details. Check a foreground run when required. Preserve evidence before changing scope, and use the smallest rollback supported by earlier baseline records.
