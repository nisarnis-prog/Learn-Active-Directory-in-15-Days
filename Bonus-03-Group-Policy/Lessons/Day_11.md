# Day 11 | Software Deployment Using GPO

Group Policy Software Installation can assign trusted MSI packages to computers. User publishing is an optional installation model. Computer assignment uses machine access to the package and normally installs during startup; it does not directly handle arbitrary EXE installers.

### Practical lab
1. On FS01, stage an authorized lab MSI in Packages and grant pilot computer accounts Read on the share and NTFS folder.
2. Open Computer Configuration > Policies > Software Settings > Software Installation. Select New > Package and supply a UNC path, then choose Assigned.
3. Link only to Pilot PCs. Restart CLIENT01 in the lab and allow startup policy processing.
4. Verify installed app/version and read Application events from MsiInstaller.

### Commands
```powershell
Get-WinEvent -FilterHashtable @{LogName='Application';ProviderName='MsiInstaller'} -MaxEvents 10
```

### Verify and recover
Expect a package install event if installation ran. Inspect startup policy and the package's vendor prerequisites. For rollback use the package removal options according to the tested uninstall plan; removing a link alone may leave software installed.
