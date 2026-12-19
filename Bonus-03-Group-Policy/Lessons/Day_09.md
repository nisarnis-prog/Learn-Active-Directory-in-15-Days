# Day 09 | WMI Filtering

A WMI filter evaluates on the target computer. A false query excludes the linked GPO. Use it when the required condition genuinely depends on local machine characteristics. OU and security group scopes are easier to operate when they can express the same requirement.

### Practical lab
1. In GPMC expand WMI Filters > New. Name the filter Lab - Workstation OS.
2. Add namespace root\CIMv2 and query SELECT * FROM Win32_OperatingSystem WHERE ProductType = 1.
3. Attach the filter on the Scope tab of a pilot GPO.
4. Compare the query result locally on a Windows 11 workstation and a Windows Server VM. Refresh and confirm denied reasons in results.

### Commands
```powershell
Get-CimInstance -Namespace root/cimv2 -Query 'SELECT * FROM Win32_OperatingSystem WHERE ProductType = 1'
```

### Verify and recover
One row is expected on a client OS and none on the server. Detach the temporary filter using Scope and recheck results. Test performance before choosing a complex provider or query.
