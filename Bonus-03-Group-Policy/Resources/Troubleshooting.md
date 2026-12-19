# Troubleshooting scenarios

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
