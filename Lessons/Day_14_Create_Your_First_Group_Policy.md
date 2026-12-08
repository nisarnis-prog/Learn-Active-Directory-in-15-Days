# Day 14 — Create Your First Group Policy

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_14_Create_Your_First_Group_Policy.png)

## Learning objectives

Create a Group Policy Object (GPO), link it to the HR OU and verify the user policy on CLIENT01.

## Prerequisites

HR OU and hr.user exist, CLIENT01 is domain-joined, and you can sign in as HR. Use a separate authorized account on DC01 that can create and link GPOs.

## Concept and example

A GPO holds Windows settings. A link attaches the GPO to a site, domain or OU. User Configuration applies according to a user's scope under normal processing, and Computer Configuration follows the computer's scope. Links inherited from parent containers can contribute settings. Link the demonstration to HR only. It follows hr.user to the applicable Windows computer even when the computer object is not in HR.

## Implementation walkthrough

1. On DC01 press Win + R → `gpmc.msc`. Expand Forest: ad.example.com → Domains → ad.example.com. Right-click the HR OU and choose Create a GPO in this domain, and Link it here.
2. Enter `HR - Restrict Control Panel`, then select OK. Confirm the link appears under HR. Right-click the new linked GPO → Edit.
3. Follow User Configuration → Policies → Administrative Templates → Control Panel. Open Prohibit access to Control Panel and PC settings. Choose Enabled → Apply → OK. Close the editor.
4. On CLIENT01 sign in as AD\hr.user. In that user's Command Prompt run `gpupdate /force`, then `gpresult /r`. Look under the user settings section for Applied Group Policy Objects. If Windows requests a sign-out, do it and sign in again before rechecking.
5. Try opening Control Panel and Settings. Expect the restriction under the HR account. Check a different department account if authorized and confirm the demonstration GPO is outside its scope. For rollback in the lab, disable only the HR link or set the specific setting to Not Configured if appropriate, then refresh and verify.

## Expected results and verification

The GPO appears in the HR user's applied settings. Control Panel or Settings access is restricted. Domain membership and DNS should remain healthy. If the GPO appears but the effect differs, check for conflicting policies and version-specific behavior.

## Common mistakes and troubleshooting

Linking at the domain root affects too many users. Selecting Computer Configuration for a user-specific test changes the applicability. If the GPO is denied or absent, check the HR user's OU, link status, inheritance, any filtering, network access to the domain, and the actual sign-in context before changing security filtering.

## Practical exercise

Write down which user is in scope and why, then demonstrate verification in gpresult and the Windows interface.

## Chapter completion checklist

- [ ] The named GPO is linked to the HR OU only.
- [ ] The user setting is enabled, applied and observed on CLIENT01.

## Official documentation

Reference links reviewed 2026-12-08.

- [Create a Group Policy Object](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/new-gpo)
- [Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- [Prohibit access to Control Panel and PC settings](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-controlpanel)
- [gpupdate command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate)
- [gpresult command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
