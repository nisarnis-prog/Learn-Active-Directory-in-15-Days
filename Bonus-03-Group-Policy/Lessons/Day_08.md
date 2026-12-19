# Day 08 | Security Filtering and Delegation

Read and Apply Group Policy determine application through security filtering. Delegation manages capabilities such as editing and modifying permissions. User policy retrieval also needs computer Read access, even when only a pilot user group receives Apply.

### Practical lab
1. Create an AD security group named Lab Pilot Users and add the pilot user.
2. In GPMC Scope, add this group to Security Filtering. Remove broad Apply only after you have arranged required Read access.
3. Under Delegation add Domain Computers with Read, confirm Advanced permissions, and avoid explicit Deny entries.
4. Re-sign in with the pilot and control accounts. Compare GP results and inspect denied reasons.

### Commands
```powershell
Get-GPPermission -Name 'Lab - Hide Run' -All -Domain ad.example.com
```

### Verify and recover
Check Lab Pilot Users for GpoApply and the computer principal for GpoRead. Capture the existing ACL first and restore it from the record if results differ from the plan. Never grant broad Edit/Delete rights to solve an Apply issue.
