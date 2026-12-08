# Day 12 — Active Directory Groups

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_12_Active_Directory_Groups.png)

## Learning objectives

Create Global Security groups and manage members without confusing membership with OU placement.

## Prerequisites

The three OUs and domain users exist. Use an account authorized to create groups and manage their membership in ADUC.

## Concept and example

Security groups are identities that can be assigned permissions. Distribution groups are mainly for email distribution and are not used to grant access. Global is a scope that suits this single-domain lab. Adding a user to a security group is a separate operation from placing their object in an OU.

## Implementation walkthrough

1. On DC01 run `dsa.msc`. Open HR, right-click HR → New → Group. Enter `HR_Users`. Under Group scope choose Global. Under Group type choose Security. Select OK.
2. Open HR_Users → Properties → Members → Add. Enter `hr.user`, select Check Names, verify the HR identity in ad.example.com, and confirm. Choose Apply or OK to save the change.
3. Repeat in Finance for Finance_Users with finance.user. Repeat in IT for IT_Users with it.user. Review each group's scope, type and Members list.
4. On CLIENT01 sign out of the HR session and sign back in as the same domain user. Run `whoami /groups` from that session. Look for the HR group. The access token is Windows' record of the user and their groups for a sign-in session.

## Expected results and verification

HR_Users contains hr.user, Finance_Users contains finance.user, and IT_Users contains it.user. These memberships do not create share access until permissions are set on Day 13.

## Common mistakes and troubleshooting

A group with the wrong type can't be used for permissions. An account already signed in may keep its old access token. Verify DC01 has the expected direct membership, then sign out and back in before testing. Do not add ordinary users to administrative groups to resolve an access problem.

## Practical exercise

Compare the Members tab for all three groups. Explain what would happen to the permissions assigned to HR_Users when a new approved member joins it.

## Chapter completion checklist

- [ ] All three groups are Global and Security.
- [ ] Each group contains its matching domain user.

## Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [whoami command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Manage user accounts in AD Users and Computers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
