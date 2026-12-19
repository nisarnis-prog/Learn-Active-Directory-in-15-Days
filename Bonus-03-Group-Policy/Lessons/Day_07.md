# Day 07 | Inheritance and Enforcement

Block Inheritance is a property of a domain or OU. It blocks ordinary links inherited from above while leaving links directly on the container available. Enforced is a property of a link. It survives downstream blocks and protects conflicting settings from lower links.

### Practical lab
1. Use the Day 06 test hierarchy.
2. In GPMC enable Block Inheritance on Kiosk. Refresh and verify that the ordinary parent link drops from the inherited list.
3. Temporarily set that parent link to Enforced and refresh again.
4. Compare Group Policy Inheritance and Group Policy Results. Verify the behavior while keeping the change isolated.

### Commands
```powershell
Get-GPInheritance -Target 'OU=Kiosk,OU=Pilot Users,DC=ad,DC=example,DC=com'
```

### Verify and recover
The output should reflect the block, while the applicable enforced ancestor can still reach the target. Undo Enforced and the OU block, then confirm normal results. Disable the two temporary Day 06 links and return the pilot user to Pilot Users. Do not enforce a domain-wide link for this exercise.
