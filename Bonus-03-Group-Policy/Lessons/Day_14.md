# Day 14 | Group Policy Backup and Recovery

Backup captures GPO data so settings can be restored in the original domain or imported to another target object. Links are external to the GPO. Record links, orders, enforcement, filters and permissions separately. Protect backups and separate working copies from the last known good snapshot.

### Practical lab
1. Create C:\Lab\GpoBackups on the management VM and protect its ACL.
2. In GPMC right-click the selected lab GPO and select Back Up. Record the description and ID.
3. Create an unlinked staging GPO and use Import Settings to validate the backup without touching the live object.
4. Compare exported Settings reports and verify target-specific references before testing a link.

### Commands
```powershell
Backup-GPO -Name 'Lab - Hide Run' -Domain ad.example.com -Path C:\Lab\GpoBackups
```

### Verify and recover
This writes a backup. To recover, use GPMC Manage Backups > Restore for the original domain or Import Settings into an unlinked staging object. A pre-change backup of the destination is essential. Rebuild necessary links from the recorded topology, then verify a pilot result.
