# Day 09 — Create Your First OU

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_09_Create_Your_First_OU.png)

## Learning objectives

Create three OUs immediately below the domain and verify their names and deletion protection.

## Prerequisites

DC01 has a healthy domain, and your signed-in account has permission to create OUs at its root. Use an authorized administrative account for this exercise.

## Concept and example

Administrators can organize accounts and computers by responsibility, delegate a narrow task such as account maintenance to an authorized team, or link a policy to selected OUs. Demo Company places HR, Finance and IT directly below the domain because the sample departments need independent administration scopes.

## Implementation walkthrough

1. On DC01 press Win + R, run `dsa.msc` and expand ad.example.com. Right-click the domain name itself → New → Organizational Unit.
2. In New Object - Organizational Unit enter `HR`, leave Protect container from accidental deletion selected, and choose OK.
3. Return to ad.example.com and repeat the same operation for `Finance` and `IT`. Avoid nesting either under HR. Select the domain and use Action → Refresh, or press F5, if the tree has not refreshed.
4. Confirm HR, Finance and IT appear at the same level directly below the domain. To verify protection, use View → Advanced Features if needed, then right-click each OU → Properties → Object. Check the protection setting. Make no other changes.

## Expected results and verification

Three distinct, protected OUs are visible at the domain root. A name that exists beneath another OU does not satisfy this exercise.

## Common mistakes and troubleshooting

If New → Organizational Unit is unavailable, confirm you right-clicked the domain or an OU and have the required rights. If creation is denied, check the account and the permissions delegated for the domain root. Avoid disabling accidental deletion protection as a workaround.

## Practical exercise

Name one support task that could be delegated for HR and one change that should remain with central administrators.

## Chapter completion checklist

- [ ] HR, Finance and IT exist directly under ad.example.com.
- [ ] Each OU retains protection from accidental deletion.

## Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [New-ADOrganizationalUnit and deletion protection](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
