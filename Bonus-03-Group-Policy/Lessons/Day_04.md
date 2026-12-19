# Day 04 | Creating and Linking GPOs

Creating a GPO produces a stored object. A link assigns scope. Configure and review an unlinked object first, then enable a pilot link. This protects unrelated computers from unfinished settings.

### Practical lab
1. In GPMC right-click Group Policy Objects and choose New. Name it Lab - Hide Run.
2. Edit User Configuration > Policies > Administrative Templates > Start Menu and Taskbar > Remove Run menu from Start Menu. Enable it.
3. Right-click Pilot Users > Link an Existing GPO and select the new object.
4. Sign in as the pilot user on CLIENT01, run gpupdate /target:user /force, and re-sign in for the shell change. Check the setting and gpresult.

### Commands
```powershell
New-GPO -Name 'Lab - Hide Run' -Domain ad.example.com
New-GPLink -Name 'Lab - Hide Run' -Target 'OU=Pilot Users,DC=ad,DC=example,DC=com' -Domain ad.example.com
```

### Verify and recover
These commands are alternative lab changes to the corresponding GUI actions. Configure the policy in the editor between them. Roll back by disabling the pilot link in GPMC, refreshing user policy, and repeating the sign-in test. Do not delete a reused object to remove one link.
