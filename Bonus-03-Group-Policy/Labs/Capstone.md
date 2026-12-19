# Capstone project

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
