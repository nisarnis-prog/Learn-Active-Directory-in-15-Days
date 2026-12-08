# Day 10 — Create Your First AD User

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_10_Create_Your_First_AD_User.png)

## Learning objectives

Create one named domain account per OU and explain the User Principal Name (UPN) used to sign in.

## Prerequisites

The three departmental OUs exist. Use an authorized account on DC01 that can create users and set passwords in those OUs. Have separate, strong temporary passwords available from a secure tool.

## Concept and example

A local account lives on one Windows computer. A domain user is created in AD DS. Its UPN is the username plus DNS suffix, such as hr.user@ad.example.com. The earlier Windows sign-in format uses a short domain name, such as AD\hr.user. These sign-in names point to the same account. A UPN can look like an email address without implying the account has a mailbox.

## Implementation walkthrough

1. Run `dsa.msc`. Expand ad.example.com, right-click HR → New → User. In the wizard use Demo as First name and HR as Last name. Verify Full name reads Demo HR.
2. In User logon name type only `hr.user` and select `@ad.example.com` in the adjacent suffix field. Verify the pre-Windows 2000 field shows the short domain AD and logon name hr.user. Choose Next.
3. Enter and confirm a unique temporary password that meets the domain password policy. Select User must change password at next logon. Leave Account is disabled clear for this exercise. Choose Next, review the details, and select Finish.
4. Repeat in Finance for Demo Finance with `finance.user@ad.example.com`. Enter only finance.user in the username field. Repeat in IT for Demo IT with `it.user@ad.example.com`. Enter only it.user, choosing the same suffix.
5. Select each OU and locate its user. Open Properties → Account and confirm the UPN and legacy name. Do not add access groups yet. The learner will test the HR sign-in on Day 11.

## Expected results and verification

Demo HR, Demo Finance and Demo IT appear in their corresponding OUs with the correct usernames. Confirm they are enabled and set to change their temporary password at first sign-in.

## Common mistakes and troubleshooting

Typing the full UPN into the username field duplicates the suffix or is rejected. If password creation fails, check the policy and choose a compliant one without weakening the policy. If the wrong OU was selected, verify the object and its intended location before correcting it.

## Practical exercise

For each user, match the display name, UPN, short sign-in name and OU. Keep actual passwords out of records and screenshots.

## Chapter completion checklist

- [ ] All three users appear in the right OUs.
- [ ] Each account has the approved UPN and a unique temporary password.

## Official documentation

Reference links reviewed 2026-12-08.

- [Manage user accounts in AD Users and Computers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
- [User name formats](https://learn.microsoft.com/en-us/windows/win32/secauthn/user-name-formats)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
