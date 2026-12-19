# Day 05 | Computer vs User Configuration

Computer settings normally follow the computer account and apply at startup and refresh. User settings normally follow the user account and apply at sign-in and refresh. Loopback is a computer policy for special-use machines. Merge appends user settings derived from computer scope after normal user policy. Replace uses the computer-scope user list instead.

### Practical lab
1. Place CLIENT01 in Pilot PCs and the pilot user in Pilot Users using Active Directory Users and Computers.
2. Record separate computer and user results on CLIENT01.
3. Create a lab GPO linked to Pilot PCs. In Computer Configuration > Policies > Administrative Templates > System > Group Policy enable Configure user Group Policy loopback processing mode and select Merge.
4. Configure a reversible user template inside that same lab GPO and compare sign-in results.

### Commands
```powershell
gpresult /scope computer /r
gpresult /scope user /r
```

### Verify and recover
Expect the loopback GPO in computer results and the computer-OU user setting during the pilot sign-in. Restore by disabling the pilot link and restarting/signing in again as needed. Avoid applying loopback broadly or using it to circumvent explicit targeting.
