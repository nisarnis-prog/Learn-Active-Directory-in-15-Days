# Day 02 | Local vs Domain Group Policy

Local Group Policy is stored on and maintained for one machine. Domain policy uses AD scope and normally processes after local policy. A conflicting applicable domain Administrative Template setting can override its local equivalent. Windows 11 Pro or Enterprise provides the editor and can participate in the domain lab.

### Practical lab
1. On CLIENT01 run gpedit.msc and find User Configuration > Administrative Templates > Start Menu and Taskbar.
2. Inspect Remove Run menu from Start Menu and record its original state.
3. Use the isolated machine to configure a local value and compare with the domain pilot setting configured on Day 04.
4. Sign out and back in as the pilot user and compare what gpresult reports for user scope.

### Commands
```powershell
gpresult /scope user /r
```

### Verify and recover
Run in the intended user's session. Verify the Resultant Set of Policy and observed behavior. Restore the original local setting from your notes, and remove any temporary opposing link used for the comparison.
