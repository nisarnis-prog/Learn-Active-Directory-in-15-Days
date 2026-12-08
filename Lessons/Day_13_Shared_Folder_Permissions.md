# Day 13 — Shared Folder Permissions

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_13_Shared_Folder_Permissions.png)

## Learning objectives

Create three department shares, apply share and NTFS permissions separately, and test permitted and denied access.

## Prerequisites

CLIENT01 is joined and DC01 has the three Global Security groups with verified members. Use authorized administrative rights on DC01. Keep a record of the original permissions and use empty folders with fictional content only.

## Concept and example

Share permissions apply when files are accessed through a network share. NTFS (New Technology File System) permissions apply to the underlying files and folders, including through a share. Network access must be granted by both layers. For example, Share Change plus NTFS Read permits reading through the network but not editing. An OU does not grant either permission. Use DC01 only for this isolated lab. A separate member file server is the normal production design.

## Implementation walkthrough

### Make the folders and configure Advanced Sharing
1. On DC01 open File Explorer. Create `C:\LabShares`, then folders HR, Finance and IT inside it. Add harmless practice files if needed. Verify you are working inside the lab VM.
2. Right-click HR → Properties → Sharing → Advanced Sharing. Select Share this folder. Enter share name HR and choose Permissions.
3. Select Add, set Locations to the lab domain if necessary, type `AD\HR_Users`, choose Check Names and verify the resolved group. Select Allow for Change and Read. Ensure authorized administrators have necessary share access. Review existing principals and remove unintended broad grants only after the correct group and administrator paths are present. Leave Deny entries unset in this exercise. Apply.
### Configure the NTFS permissions
1. Open the HR folder Properties → Security → Edit → Add. Resolve AD\HR_Users and select Allow for Modify. The resulting subordinate permissions may include read and write. Apply to the folder and its contents for the exercise.
2. Under Security → Advanced, review who has access, the Applies to scope and where each entry is inherited from. Preserve Administrators and SYSTEM access. Do not strip all inherited entries. If inappropriate broad permissions come from the parent, correct the parent only when the scope is intended for all its children. Otherwise, on the target choose Disable inheritance → Convert inherited permissions into explicit permissions. Review and remove only inappropriate entries. Confirm administrators retain the required access before applying. Review existing files if permission propagation or ownership differs.
3. Repeat the share and NTFS steps for Finance with Finance_Users and IT with IT_Users. Verify each share name matches its folder. Do not grant HR any Finance or IT access for the lab test.
### Test from CLIENT01
1. Sign in as `AD\hr.user` after refreshing membership. In a new File Explorer window enter `\\DC01\HR`. Expect access. Create a harmless test file to verify Modify, then remove it if desired.
2. Open `\\DC01\Finance`. Expect access denied if the HR account has no other applicable grants. Use a fresh sign-in session if Windows is using another identity for an existing connection.
3. If the result differs, confirm the active account and token with `whoami` and `whoami /groups`. On DC01 compare share permissions, NTFS Security and Advanced → Effective Access. Effective Access helps inspect NTFS permissions; verify the share layer separately. Distinguish access denial from an unreachable server or share name typo before changing permissions.

## Expected results and verification

The three shares map only to the appropriate department folders. A regular HR session can access and modify content in HR and cannot open Finance under the intended grants. Verify any unexpected success as carefully as an unexpected denial.

## Common mistakes and troubleshooting

Sharing a folder is not the same as configuring NTFS access. A broad inherited Allow can still grant access through a group. Check group memberships and both permission layers. An administrator session can hide a misconfiguration, so test with the intended standard user.

## Practical exercise

Write a small access matrix listing expected read and modify results for HR, Finance and IT. Test HR on both an allowed and a denied path.

## Chapter completion checklist

- [ ] Each share and folder permission uses the intended departmental group.
- [ ] Administrators and SYSTEM retain necessary access.
- [ ] Standard-user allow and deny tests match expectations.

## Official documentation

Reference links reviewed 2026-12-08.

- [Windows access control overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control)
- [Windows SMB overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
