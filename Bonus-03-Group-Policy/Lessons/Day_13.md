# Day 13 | Drive Mapping, Printers and Desktop

User preferences can map a department share or add a printer connection. A user policy can point to accessible wallpaper. Startup scripts execute in computer context and logon scripts execute in user context. Use small idempotent scripts and approved readable content.

### Practical lab
1. Create a user preference Drive Maps item for F: using Update and the UNC path `\\FS01\Finance.`
2. Target Lab Pilot Users and verify share and NTFS access with a standard account.
3. In Preferences > Control Panel Settings > Printers create an approved shared printer item if the lab has a print server. Keep driver installation protections.
4. For wallpaper use User Configuration > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper. For scripts use the relevant Windows Settings > Scripts node and a harmless logging script.

### Commands
```powershell
Get-PSDrive -Name F -ErrorAction SilentlyContinue
Test-Path '\\FS01\Finance'
```

### Verify and recover
Expect F: only in the intended session, and successful share access for authorized users. Remove mappings with a tested scoped Delete item when required; remove script assignments and restore the wallpaper setting. Use a pre-staged approved signed printer driver with administrator involvement where required.
