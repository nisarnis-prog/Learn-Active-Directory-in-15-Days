# Day 10 | Group Policy Preferences

Preferences create and maintain practical items such as files, drive maps and shortcuts. Create adds an absent item, Replace recreates it, Update changes selected properties and can create an absent item, and Delete removes it. These actions are extension-dependent. Some values can remain after scope changes.

### Practical lab
1. In the pilot user GPO, open User Configuration > Preferences > Windows Settings > Shortcuts.
2. Create an Update shortcut named Lab Tools on the desktop with an approved local target such as notepad.exe.
3. On Common enable Item-level targeting and select Lab Pilot Users.
4. Refresh as pilot and control users. Compare the desktop and verify processing events.

### Commands
```powershell
gpupdate /target:user /force
```

### Verify and recover
Expect the pilot user to see the shortcut after refresh; the control account should remain unaffected. To roll back, apply a targeted Delete item or use an appropriate remove-when-no-longer-applied option planned up front. Confirm deletion before removing the cleanup policy. Keep passwords out of preferences.
