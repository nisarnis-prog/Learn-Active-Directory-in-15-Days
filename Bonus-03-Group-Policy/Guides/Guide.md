# Learn Group Policy from Scratch in 15 Days

Prepared by Nisar Muhammad · @nisarmohammed

## Lab setup and prerequisites

### Required VMs and accounts
Use an isolated virtual switch with no live-network bridge. Install Windows Server 2025 on DC01 (192.168.50.10/24) and Windows 11 Pro or Enterprise on CLIENT01 (192.168.50.20/24). Join ad.example.com using DC01 for DNS. FS01 (192.168.50.40/24) is the optional domain-joined server for shares, MSI and printer labs. Use an authorized lab administrator, a standard pilot user and a control user.

### Prepare the directory and tools
1. Follow the Active Directory guide for forest setup and domain join. Confirm DNS and time. Day 15 supplies the SRV check.
2. Create Pilot PCs and Pilot Users OUs at the domain root. Move CLIENT01 and the pilot user into the corresponding OUs. Leave DC01 in Domain Controllers and the control user outside the pilot OU and group.
3. Create Lab Pilot Users as a security group and add the pilot user. On FS01, share the lab Finance folder as `\\FS01\Finance` and grant the pilot group the intended SMB and NTFS access. Verify with both users before configuring a drive-map preference.
4. Install GPMC and the GroupPolicy module on the management system. Use Windows PowerShell 5.1. The default password policy example also needs the ActiveDirectory module. Create C:\Lab on systems that write reports.

### Related learning and safety
Use Networking Days 06-11 for addressing and infrastructure protocols, DNS Days 04, 08 and 10 for AD DNS, and the DHCP guide for an optional isolated DHCP exercise. Record GPO and link baselines and retain console access. Keep credentials and reports private. New-GPO and New-GPLink make lab changes, Backup-GPO writes backups, and gpupdate reapplies policy. Get-* inventory commands read configuration unless they explicitly write a report.


## Day 01 | What Is Group Policy?

A GPO pairs an AD Group Policy Container, which holds metadata and permissions, with a Group Policy Template in SYSVOL, which holds files such as Registry.pol and scripts. The client reads applicable GPO information from a domain controller and invokes client-side extensions to apply settings. A GPO can exist with no links, and one GPO can be linked to several containers.

### Practical lab
1. On DC01, open GPMC and expand Forest > Domains > ad.example.com > Group Policy Objects.
2. Open an existing lab GPO and compare Details (unique ID and versions), Settings (definitions) and Scope (links and filtering).
3. Browse the domain SYSVOL Policies folder and match the GUID to its folder without editing anything.
4. On CLIENT01, capture a computer-scope baseline from an elevated prompt.

### Commands
```powershell
Get-GPO -All -Domain ad.example.com | Select-Object DisplayName, Id, GpoStatus
```

### Verify and recover
Expect a row per visible GPO. On CLIENT01, gpresult /scope computer /r lists applicable computer policies for the current result. This exercise reads settings, so there is nothing to roll back. Avoid directly editing either GPO component.


## Day 02 | Local vs Domain Group Policy

Local Group Policy is stored on and maintained for one machine. Domain policy uses AD scope and normally processes after local policy. A conflicting applicable domain Administrative Template setting can override its local equivalent. Windows 11 Pro or Enterprise provides the editor and can participate in the domain lab.

### Practical lab
1. On CLIENT01 run gpedit.msc and find User Configuration > Administrative Templates > Start Menu and Taskbar.
2. Inspect Remove Run menu from Start Menu and record its original state.
3. Use the isolated machine to configure a local value and compare with the domain pilot setting configured on Day 04.
4. Sign out and back in as the pilot user and compare what gpresult reports for user scope.

### Commands
```powershell
gpresult /scope user /r
```

### Verify and recover
Run in the intended user's session. Verify the Resultant Set of Policy and observed behavior. Restore the original local setting from your notes, and remove any temporary opposing link used for the comparison.


## Day 03 | Group Policy Management Console

GPMC separates object inventory from linked views. Group Policy Results queries actual processing for a computer and user. Group Policy Modeling predicts a result based on proposed membership and OU placement. Each tool answers a different operational question.

### Practical lab
1. On Server Manager select Add Roles and Features > Features > Group Policy Management, or add RSAT Group Policy Management Tools on Windows 11.
2. Open gpmc.msc. Inspect the domain and Pilot Users OU.
3. Open Group Policy Objects, select a GPO, and inspect Scope, Details, Settings and Delegation.
4. Run the Group Policy Results Wizard for CLIENT01 after a pilot sign-in. Save the resulting report.

### Commands
```powershell
Get-GPOReport -All -Domain ad.example.com -ReportType Html -Path C:\Lab\GpoInventory.html
```

### Verify and recover
Create C:\Lab first. The command writes an HTML file locally and reads directory policy. Compare a definition with the actual result. Protect reports because they reveal scope and configuration. Remove only the exported lab report when finished.

### Operational supplement: Administrative Templates and Central Store
ADMX files define registry-based policy options. ADML files provide localized labels and explanations. They are editor definitions; installing new templates alone does not configure endpoints.

1. In an isolated lab, select the approved Windows 11 template release from Microsoft and extract its matching ADMX and language folders to a staged folder. Record the release and required locales.
2. Back up the current store and inspect vendor templates that must be retained. Use \\ad.example.com\SYSVOL\ad.example.com\Policies\PolicyDefinitions as the active domain Central Store. When replacing an existing store, schedule a change and stage alongside it before switching the folder name.
3. Confirm files replicate and open GPMC against a test DC or administration station. Verify expected categories, required locales and existing policy settings. Test support on the target OS before configuring a newly exposed setting.
4. If schema errors or language mismatches occur, restore the known-good staged folder, allow replication and reopen the editor. Do not overwrite C:\Windows\PolicyDefinitions with Central Store deployment packages.


## Day 04 | Creating and Linking GPOs

Creating a GPO produces a stored object. A link assigns scope. Configure and review an unlinked object first, then enable a pilot link. This protects unrelated computers from unfinished settings.

### Practical lab
1. In GPMC right-click Group Policy Objects and choose New. Name it Lab - Hide Run.
2. Edit User Configuration > Policies > Administrative Templates > Start Menu and Taskbar > Remove Run menu from Start Menu. Enable it.
3. Right-click Pilot Users > Link an Existing GPO and select the new object.
4. Sign in as the pilot user on CLIENT01, run gpupdate /target:user /force, and re-sign in for the shell change. Check the setting and gpresult.

### Commands
```powershell
New-GPO -Name 'Lab - Hide Run' -Domain ad.example.com
New-GPLink -Name 'Lab - Hide Run' -Target 'OU=Pilot Users,DC=ad,DC=example,DC=com' -Domain ad.example.com
```

### Verify and recover
These commands are alternative lab changes to the corresponding GUI actions. Configure the policy in the editor between them. Roll back by disabling the pilot link in GPMC, refreshing user policy, and repeating the sign-in test. Do not delete a reused object to remove one link.


## Day 05 | Computer vs User Configuration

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


## Day 06 | Group Policy Processing Order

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


## Day 07 | Inheritance and Enforcement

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


## Day 08 | Security Filtering and Delegation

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


## Day 09 | WMI Filtering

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


## Day 10 | Group Policy Preferences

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


## Day 11 | Software Deployment Using GPO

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


## Day 12 | Windows Security and Restriction Policies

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


## Day 13 | Drive Mapping, Printers and Desktop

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


## Day 14 | Group Policy Backup and Recovery

Backup captures GPO data so settings can be restored in the original domain or imported to another target object. Links are external to the GPO. Record links, orders, enforcement, filters and permissions separately. Protect backups and separate working copies from the last known good snapshot.

### Practical lab
1. Create C:\Lab\GpoBackups on the management VM and protect its ACL.
2. In GPMC right-click the selected lab GPO and select Back Up. Record the description and ID.
3. Create an unlinked staging GPO and use Import Settings to validate the backup without touching the live object.
4. Compare exported Settings reports and verify target-specific references before testing a link.

### Commands
```powershell
Backup-GPO -Name 'Lab - Hide Run' -Domain ad.example.com -Path C:\Lab\GpoBackups
```

### Verify and recover
This writes a backup. To recover, use GPMC Manage Backups > Restore for the original domain or Import Settings into an unlinked staging object. A pre-change backup of the destination is essential. Rebuild necessary links from the recorded topology, then verify a pilot result.


## Day 15 | Group Policy Troubleshooting

Start with the affected account, computer, expected setting and time. A GPO can fail through discovery, network access, targeting, replication or extension processing. A processed GPO can also lose precedence or require a new sign-in or restart.

### Practical lab
1. Verify CLIENT01 uses 192.168.50.10 for lab DNS and resolves the domain controller's SRV records.
2. Confirm account placement and enabled links. Check Read/Apply, WMI, block inheritance and Enforced.
3. On CLIENT01 refresh intentionally and export gpresult HTML from the affected session, elevating for computer data.
4. In Event Viewer inspect Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational and correlate the activity with the failing refresh.

### Commands
```powershell
Resolve-DnsName -Type SRV '_ldap._tcp.dc._msdcs.ad.example.com'
gpresult /r
gpresult /h C:\Lab\gp-result.html
```

### Verify and recover
Use gpupdate /force only when ready for a reprocessing attempt. Use rsop.msc for a local view and prefer gpresult HTML for broader diagnostic details. Check a foreground run when required. Preserve evidence before changing scope, and use the smallest rollback supported by earlier baseline records.


## Troubleshooting scenarios

### 01 | GPO listed with no effect
Inspect Scope for links. Create a link only at the planned Pilot OU, then collect another result.

### 02 | GPO listed on one DC but missing on another
Compare which DC GPMC is using, check AD replication and SYSVOL health, and resolve replication before editing again.

### 03 | gpedit is unavailable
Verify Windows edition and use a supported Windows 11 Pro or Enterprise lab VM.

### 04 | User results show the wrong account
Run from the pilot session or request the correct user in Group Policy Results. Validate the account before comparing settings.

### 05 | The Results Wizard cannot connect
Check permissions, name resolution, RPC and management firewall policy. Run gpresult locally if remote access is restricted.

### 06 | GPMC shows unexpected versions
Check the DC selected in GPMC and compare AD and SYSVOL version metadata. Investigate replication before trusting the report.

### 07 | New policy stays absent
Check linked OU, link enabled state and User Configuration GPO Status before changing permissions.

### 08 | Behavior changes for a second OU
Inspect all current links on Scope. Restore the shared object from its record if necessary and use a separate pilot GPO for the new value.

### 09 | Loopback setting never activates
Check that the enabling setting is computer-side and the computer can read and apply the GPO. Verify its computer result first.

### 10 | A support user inherits restrictions at a kiosk
Review computer-scope user settings and security filtering. Disable the pilot link if support access is threatened.

### 11 | Unexpected same-OU winner
Check Link Order and if either link is enforced. Read the setting-level result rather than inferring the answer from the GPO list.

### 12 | Child GPO fails to override parent
Check whether the parent link is enforced and whether the child GPO passes filtering and config status.

### 13 | Blocked child still receives an ancestor GPO
Inspect the ancestor link for Enforced and confirm that a second direct link is not responsible.

### 14 | Expected baseline disappears in one OU
Review Block Inheritance and compare nearby OUs. Restore the required baseline through a deliberate scoped link or remove an unintended block.

### 15 | Pilot user receives Access Denied
Review effective Read and Apply, nested membership and any Deny. Verify computer Read separately.

### 16 | Help desk can edit policy unexpectedly
Audit GPMC Delegation for inherited or group-based rights. Revoke the unintended editor grant through change control.

### 17 | Filter returns false on all clients
Run the exact query in the same namespace on each target class. Correct properties, namespace and comparison types.

### 18 | Logon slows following filter deployment
Compare processing logs before and after. Replace expensive queries with simpler conditions or suitable OU/group targeting.

### 19 | Desktop shortcut exists for a non-pilot account
Inspect item-level targeting and stale state. Apply a carefully scoped cleanup item if it is left over from earlier tests.

### 20 | A mapped drive disconnects at refresh
Check whether Replace is in use. Pilot Update where managing the same item without recreation is sufficient.

### 21 | MSI works by hand but fails at startup
Confirm the computer account can read the UNC path and network startup timing supports foreground policy.

### 22 | MSI reports missing dependency
Check Application logs and package vendor documentation. Stage the approved prerequisite in the lab before retrying.

### 23 | Remote management stops after a firewall pilot
Use console access, check the active profile and applicable rules, then disable or amend the pilot link and retest.

### 24 | A domain user ignores a workstation lockout setting
Check domain account policy and resultant fine-grained settings. The member machine local-account configuration is a different scope.

### 25 | F: already belongs to a different app
Coordinate an unused letter or use a UNC shortcut. Avoid overwriting the mapping until impact is understood.

### 26 | Wallpaper applies but image is blank
Test UNC access in the user session and verify the file exists. Use a stable approved image path.

### 27 | Backup exists but the GPO is still unlinked
Rebuild the approved link from inventory and verify order, enforcement and filtering. A successful restore alone does not establish scope.

### 28 | Import retained unexpected target settings or permissions
Compare destination report and scope/ACL independently. Revert from the pre-import backup if behavior differs from the intended recovery.

### 29 | gpupdate says success but a user setting appears unchanged
Check winning settings and extension timing. Re-sign in where required and verify the observed behavior again.

### 30 | CLIENT01 cannot locate the domain
Check resolver configuration and test the AD SRV record. Restore correct lab DNS, then confirm time and domain availability before repeating policy refresh.


## Interview questions and answers

### 01 | Why can the same GPO reach several OUs?
Each link points to the same object. Editing that object changes the settings for every applicable link, so inspect all links before editing.

### 02 | Where are policy files kept?
SYSVOL holds the template. AD holds the container and metadata. Both components must be available and consistent for reliable processing.

### 03 | Who applies the setting?
The client-side extension evaluates and applies settings on the target. A DC provides directory information and files, and does not push each desktop setting.

### 04 | When is local policy useful?
On standalone machines or during isolated exploration. A per-machine editor becomes difficult to maintain and audit at fleet scale.

### 05 | Why can gpedit show one value while the desktop behaves differently?
It shows the local definition. An applicable domain GPO can provide the effective value for the same setting.

### 06 | Which console reviews domain links?
Use GPMC. Local gpedit edits local policy and cannot report the domain's link topology.

### 07 | How do Settings and Results differ?
Settings lists configured items in one GPO. Results shows what the target processed and can identify the winning GPO.

### 08 | What is Modeling useful for?
It predicts how a move or group change could affect scope. Actual Results remain the verification after deployment.

### 09 | Why use GUIDs in change records?
Names are editable and can be confused. GUIDs keep inventory and backup records tied to the original object.

### 10 | Can an unlinked GPO have configured settings?
Yes. It is useful for staging. The object can be reviewed and backed up before it enters any target's scope.

### 11 | Does unlinking delete the GPO?
No. It removes one relationship. Other links continue to refer to the object.

### 12 | Why test an actual sign-in after gpupdate?
Shell behavior and extensions may need foreground processing or a new user shell. A successful background refresh alone is an incomplete verification.

### 13 | What determines normal user scope?
The user account's site/domain/OU context, subject to applicable filtering and policy rules. A user's computer OU does not ordinarily replace that list.

### 14 | When is Replace appropriate?
For isolated special-use machines whose session experience should derive from computer placement. Test with pilot and support accounts.

### 15 | What does Merge change?
It processes the normal user list, then the computer-scope user list. A later applicable conflicting setting can take precedence.

### 16 | Does LSDOU mean every later setting wins?
No. Extension-specific merge behavior, link enforcement and filtering affect the practical result.

### 17 | What does Link Order 1 mean?
It is the highest default precedence at that one container. It does not by itself override an enforced ancestor.

### 18 | Why use a child OU for testing?
It isolates the test and makes scopes easy to compare. Placement must be separated from filtering when diagnosing the results.

### 19 | Does Block Inheritance disable a directly linked GPO?
No. The block applies to ordinary inherited links. Local links and enforced inherited links can still apply.

### 20 | Does enforcement bypass security or WMI filtering?
No. The GPO still has to be applicable to the target and pass the relevant checks.

### 21 | Why be cautious with enforcement?
It reduces local control and complicates recovery. Use scope and measured exception design before deciding to enforce.

### 22 | Why can a user GPO fail even if the user has Apply?
The computer needs to read the GPO when retrieving user policy. Add the needed computer Read permission without granting unnecessary Apply.

### 23 | How do GpoEdit and GpoApply differ?
GpoEdit administers settings. Read and Apply determine whether a target processes policy.

### 24 | Why use a new sign-in after adding a user to a group?
The existing sign-in token may lack the new membership. A fresh session helps verify the intended authorization state.

### 25 | Does ProductType 1 identify Windows 11 exclusively?
No. It identifies a workstation OS, including other Windows client versions.

### 26 | Where is WMI filtering evaluated?
On the target machine. Checking a query on the administrator workstation is useful only when that workstation represents the target.

### 27 | Can a WMI filter be shared?
Yes. Check all GPO associations before altering it, as changes can affect many scopes.

### 28 | What is the difference between Update and Replace?
Update changes specified properties; Replace may delete then recreate the item. For mapped drives, recreating can briefly disconnect users.

### 29 | What is item-level targeting?
A condition for a single preference item after the GPO is in scope, whereas security filtering controls eligibility of the GPO.

### 30 | Can a preference survive unlinking?
Yes. Plan explicit removal or supported cleanup options rather than assuming reversal.

### 31 | Why use a UNC path?
The computer accesses files from the network at startup. A drive letter mapped for a user is unavailable to that machine context.

### 32 | Which permissions are required?
Allow target machine accounts to read through both share and NTFS ACLs. Restrict write access to package maintainers.

### 33 | Why verify a publisher signature or source?
System-level installation of a substituted package carries high impact. Secure the share and verify exactly what the client installs.

### 34 | Where do domain lockout settings belong?
In the domain-account policy model at domain scope, or in eligible fine-grained configuration. An OU-level member computer policy affects local account settings.

### 35 | Why should firewall pilots preserve console access?
A bad rule can lock out remote administration. Console availability lets you restore the planned configuration without opening broader network access.

### 36 | Why test both normal and admin accounts?
It checks the intended restriction and continuity of authorized support access with realistic identities.

### 37 | Why does a mapping succeed but opening the drive fails?
A preference can create a mapping while share and NTFS ACLs still deny content access. Test as the actual user.

### 38 | Should printer policies lower driver security to avoid prompts?
Keep the protection. Stage an approved driver with authorized administrator involvement and validate deployment with a standard user.

### 39 | When should scripts be idempotent?
Always design repeated startup or logon runs to produce the same intended state. Repeated execution should not duplicate files or accumulate unwanted changes.

### 40 | How do Import and Restore differ?
Import puts backed-up settings into an existing chosen target. Restore is for recovering the originally backed-up GPO in its original domain.

### 41 | Why record links independently?
A link is associated with a container. A GPO backup alone cannot reconstruct the intended deployment topology.

### 42 | What might need a migration table?
References to groups and UNC paths can differ in the destination domain. Review or translate those before linking.

### 43 | How do you distinguish a denied GPO from a losing setting?
First use the applied/denied list. An applied GPO can lose an individual conflict, so inspect setting-level winning GPO where reported.

### 44 | Which evidence helps isolate transient failures?
Time-stamped result and operational events, client/DC identity, versions and the exact account and context. Compare with a working peer.

### 45 | Does gpupdate fix every deployment problem?
No. It requests processing; it does not fix a wrong OU, access denial, bad filter, missing SYSVOL file or required foreground event.

### 46 | Why version a Central Store?
It separates editor schema upgrades from policy rollout. Preserve the known-good ADMX/ADML set and validate language files and editor behavior before switching.

### 47 | What should you compare during SYSVOL diagnosis?
Compare reachability, the relevant policy folder and version information for the DC the client contacted. Compare with a known healthy DC before changing policy.

### 48 | Why avoid testing with Domain Admin?
An elevated administrator may bypass real limitations or receive different policies. Validate with the actual pilot identity and use authorized elevation only for management.

### 49 | What does invoking a remote policy update prove?
It schedules or requests processing. Collect GP results and extension events from the target to establish whether settings applied.

### 50 | When is a GPO backup insufficient for rolling back?
When deployment links, external packages, scripts or settings with persistent effects changed. Preserve external dependencies and plan a verification and cleanup pass.


## Practical exercises

1. Identify a GPO by display name and GUID.

2. Plan a test of local versus domain precedence.

3. Choose the correct tool before an OU move.

4. Disable a pilot link and demonstrate rollback.

5. Predict behavior when a pilot user signs in on two PCs.

6. Draw the path for a user in Kiosk.

7. Show the effect of an enforced parent with a blocked child.

8. Separate application from editor delegation.

9. Predict the results for CLIENT01 and DC01.

10. Choose an action to edit a lab shortcut.

11. Design a one-device package pilot.

12. Verify the active profile before and after a pilot.

13. Validate drive map and permissions separately.

14. Recover a setting into an unlinked copy.

15. Build a ticket-quality diagnostic record.


## Exercise answers

1. Match the Details GUID to the SYSVOL Policies subfolder. The GUID identifies the object if it is renamed.

2. Use a single pilot account and deliberately opposing values for one registry policy. Record both baselines and verify the domain winner with an RSoP report.

3. Use Modeling to preview, Settings to inspect the source definition, and Results after the move to confirm actual behavior.

4. Use the link's Link Enabled toggle, then refresh and sign in as the same pilot user. Retain the object and compare before/after results.

5. Without loopback, both use the normal user list. The computer-OU user settings can differ where loopback is enabled.

6. Start with local/site/domain, then Pilot Users, then Kiosk. For the ordinary scalar setting, expect the applicable Kiosk GPO to win.

7. Record the inherited set before block, after block, and after enforcement. The enforced ancestor is eligible again even with the block in place.

8. Grant target user group Read and Apply, computer group Read, and approved editors only the delegated administrative rights they need.

9. CLIENT01 returns its workstation OS object. A domain controller does not satisfy ProductType = 1.

10. Use Update to change only the necessary properties. Use a scoped Delete during teardown, then verify absence.

11. Use Pilot PCs, a secured share and an authorized MSI. Record installer event, installed version, reboot requirement and validated uninstall.

12. Record the profile and required management path, change only the pilot rule, then compare profile, GPO report and connectivity.

13. Sign in as pilot and control users. Check mapping, test approved read access on F:, and inspect preference events if any result differs.

14. Import into staging and compare settings, references and identity with the original. Link only after approval and a recorded pilot test.

15. Capture expected versus actual behavior, result and events, scope and filter evidence, one controlled fix and before/after verification.


## Capstone project

### Objective
Deploy one isolated workstation configuration and one departmental user resource for a fictional finance team. Verify the distinction between computer and user scope, reproduce one controlled fault and recover without changing existing baseline policies.

### Plan and implement
1. Capture an inventory, OU placement, link order and current RSoP. Save source backups for GPOs you plan to edit. Put CLIENT01 in Pilot PCs and a standard account in Pilot Users.
2. Create an unlinked Lab - Workstation Baseline. Add a reversible Administrative Template setting or an explicitly approved test firewall rule. Link it only to Pilot PCs and confirm console access before refresh.
3. Create a separate Lab - Finance Resources GPO. Configure the F: preference for `\\FS01\Finance` and target Lab Pilot Users. Preserve required computer Read access. Confirm the standard user can access the share and a control user has neither the mapping nor access.
4. In the closed lab, briefly disable the resource link. Save the resultant report and compare the applicable GPO list. Remember that an existing preference may persist. Restore the link and verify the intended preference. A missing application and a stale leftover are separate findings.
5. Capture two result reports, the two GPO backups, a link/filter inventory, app or file access evidence, and a short summary of what changed. Identify who can manage each GPO and who receives it.

### Acceptance tests
CLIENT01 has the planned computer setting. The pilot user has the intended mapping and working share access. The control user lacks the mapping. Disabled-link evidence shows a scope failure. The recovery report shows the intended GPO again. A screenshot or report excerpt should identify the target, time and winning GPO where supported.

### Rollback
Disable both new links, run a deliberate refresh, and restart or sign in again as required. Apply the tested scoped drive-map Delete item if cleanup was not automatic. Verify both accounts, administrative access and the computer baseline. Retain the unlinked objects until the evidence has been reviewed.


## Command reference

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


## Glossary

ADMX / ADML | Neutral policy template and its localized language resource.

Apply Group Policy | Permission that helps determine whether a principal receives an eligible GPO.

Block Inheritance | Container setting that blocks ordinary inherited GPO links.

Client-side extension | Component that processes a category of policy, such as registry or preferences.

Central Store | Shared SYSVOL PolicyDefinitions folder used by policy editors for templates.

Enforced | Link flag that survives downstream blocks and protects its setting precedence.

GPC / GPT | Directory container and SYSVOL template components of a GPO.

GPMC | Group Policy Management Console.

Item-level targeting | Conditions that govern a single Group Policy Preferences item.

LSDOU | Normal Local, Site, Domain, then Organizational Unit processing sequence.

Loopback | Computer-controlled selection of user policy for special-use machines.

RSoP | Resultant Set of Policy, used to describe or report effective processing.

SYSVOL | Domain share holding replicated policy files and scripts.

WMI filter | A target-side query condition for GPO eligibility.


## Official references and related courses

- [Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- [GroupPolicy module command reference](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/?view=windowsserver2025-ps)
- [Manage the Central Store](https://learn.microsoft.com/en-us/troubleshoot/windows-client/group-policy/create-and-manage-central-store)
- [gpresult command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)
- [gpupdate command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate)
- [Active Directory in 15 Days](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days)
- [DHCP Server guide and lab](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/tree/main/Bonus-01-DHCP-Server)
- [DNS Server guide and lab](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/tree/main/Bonus-02-DNS-Server)
- [Networking in 15 Days](https://github.com/nisarnis-prog/Learn-Networking-from-Scratch-in-15-Days)
