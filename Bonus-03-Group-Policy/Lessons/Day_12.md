# Day 12 | Windows Security and Restriction Policies

Domain password and lockout settings apply to domain accounts from the domain-level policy model; fine-grained password policies can set different rules for eligible users or global security groups. Member-computer local accounts have their own policy. Firewall rules, removable storage settings and administrative controls should be independently piloted.

### Practical lab
1. Inspect domain account policy without changing it.
2. In a lab-only computer GPO open Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security. Inspect profile defaults and create a separately named pilot rule only against a planned test service.
3. Find Administrative Templates > System > Removable Storage Access and select a reversible test setting.
4. Verify policy on CLIENT01 and confirm required management traffic still works.

### Commands
```powershell
Get-ADDefaultDomainPasswordPolicy -Identity ad.example.com
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

### Verify and recover
The first requires the ActiveDirectory module; the second reads the local firewall setting. Capture a baseline and preserve console access before the pilot. Disable the pilot policy to roll back, refresh, and verify the active profile and required connections.
