# Command reference

### Day 01 | What Is Group Policy?
```powershell
Get-GPO -All -Domain ad.example.com | Select-Object DisplayName, Id, GpoStatus
```

### Day 02 | Local vs Domain Group Policy
```powershell
gpresult /scope user /r
```

### Day 03 | Group Policy Management Console
```powershell
Get-GPOReport -All -Domain ad.example.com -ReportType Html -Path C:\Lab\GpoInventory.html
```

### Day 04 | Creating and Linking GPOs
```powershell
New-GPO -Name 'Lab - Hide Run' -Domain ad.example.com
New-GPLink -Name 'Lab - Hide Run' -Target 'OU=Pilot Users,DC=ad,DC=example,DC=com' -Domain ad.example.com
```

### Day 05 | Computer vs User Configuration
```powershell
gpresult /scope computer /r
gpresult /scope user /r
```

### Day 06 | Group Policy Processing Order
```powershell
Get-GPInheritance -Target 'OU=Kiosk,OU=Pilot Users,DC=ad,DC=example,DC=com' -Domain ad.example.com
```

### Day 07 | Inheritance and Enforcement
```powershell
Get-GPInheritance -Target 'OU=Kiosk,OU=Pilot Users,DC=ad,DC=example,DC=com'
```

### Day 08 | Security Filtering and Delegation
```powershell
Get-GPPermission -Name 'Lab - Hide Run' -All -Domain ad.example.com
```

### Day 09 | WMI Filtering
```powershell
Get-CimInstance -Namespace root/cimv2 -Query 'SELECT * FROM Win32_OperatingSystem WHERE ProductType = 1'
```

### Day 10 | Group Policy Preferences
```powershell
gpupdate /target:user /force
```

### Day 11 | Software Deployment Using GPO
```powershell
Get-WinEvent -FilterHashtable @{LogName='Application';ProviderName='MsiInstaller'} -MaxEvents 10
```

### Day 12 | Windows Security and Restriction Policies
```powershell
Get-ADDefaultDomainPasswordPolicy -Identity ad.example.com
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

### Day 13 | Drive Mapping, Printers and Desktop
```powershell
Get-PSDrive -Name F -ErrorAction SilentlyContinue
Test-Path '\\FS01\Finance'
```

### Day 14 | Group Policy Backup and Recovery
```powershell
Backup-GPO -Name 'Lab - Hide Run' -Domain ad.example.com -Path C:\Lab\GpoBackups
```

### Day 15 | Group Policy Troubleshooting
```powershell
Resolve-DnsName -Type SRV '_ldap._tcp.dc._msdcs.ad.example.com'
gpresult /r
gpresult /h C:\Lab\gp-result.html
```
