# Day 06 | Group Policy Processing Order

Local, site, domain, parent OU and child OU establish the normal processing sequence. Link Order 1 has highest precedence among links at one container. Evaluated settings can merge, and an enforced higher link alters normal conflict behavior.

### Practical lab
1. In AD Users and Computers create a child OU named Kiosk under Pilot Users and move only the pilot user into it.
2. Link an ordinary parent GPO and a separate child GPO defining opposing settings for Remove Run menu.
3. Confirm both links are enabled and neither is enforced.
4. Refresh and sign in as the target. Open Group Policy Results and identify the winning GPO for that setting.

### Commands
```powershell
Get-GPInheritance -Target 'OU=Kiosk,OU=Pilot Users,DC=ad,DC=example,DC=com' -Domain ad.example.com
```

### Verify and recover
Compare GpoLinks and InheritedGpoLinks. Expect the applicable child value for this example. Keep the ordinary parent and child links and the test user in Kiosk for Day 07. After Day 07, disable both temporary links and return the user to Pilot Users.
