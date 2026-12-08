# Day 15 — Daily AD Administration

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_15_Daily_AD_Administration.png)

## Learning objectives

Practice safe account operations, verify the expected access and troubleshoot common sign-in or policy issues.

## Prerequisites

Days 01–14 completed. Use authorized lab administrative credentials on DC01. For production requests, confirm the requester's identity using approved procedures, confirm authorization and scope, and record the required approval or ticket before any sensitive change.

## Concept and example

A support request is a sequence of checks and a controlled change. A user who forgot a password, a user whose account locked, and a user who lost group access need different remedies. In the lab, Demo Finance can be used for a reversible workflow. Avoid altering the verified HR setup if it is needed for later checks.

## Implementation walkthrough

1. Create an account with the Day 10 wizard when authorized. Choose the correct OU, check for duplicates, verify required identity details and handle temporary credentials through an approved channel. In this course the final validated lab inventory remains the three approved users.
2. Reset a forgotten password: in `dsa.msc`, locate the intended user and check Properties → Account. Right-click the user → Reset Password. Set a unique temporary password, require change at next logon when appropriate, and transmit it through an approved confidential method. Confirm sign-in with the account holder using the approved process.
3. Unlock a locked account: open user Properties → Account and select the available unlock option for a locked account, or use the unlock option on the password reset dialog when applicable. Record the cause first if repeated lockouts suggest a stale credential in an app or scheduled task. An account can be disabled independently of being locked.
4. Disable or enable: right-click the correct user → Disable Account or Enable Account as authorized. Confirm Properties → Account reflects the change. Disabling an account does not necessarily end existing sessions immediately. In production follow the separate session revocation procedure where relevant.
5. Adjust membership: open the group Properties → Members → Add or Remove. Verify the change, then refresh the user's sign-in session before testing access. To move an object, right-click it → Move and choose the authorized OU. Check the new location, delegated rights and expected policy effects.
6. Troubleshoot sign-ins from CLIENT01: check `whoami`, `ipconfig /all`, `nslookup ad.example.com`, and `nltest /dsgetdc:ad.example.com`. If the account is healthy, compare clock status using `w32tm /query /status`. For Group Policy run `gpupdate /force` and `gpresult /r` in the affected user's session.

## Expected results and verification

Each change has an observed result in ADUC and, when applicable, a matching result on CLIENT01. Restore any temporary course changes. Keep the original group membership and HR policy available for the final check.

## Common mistakes and troubleshooting

Avoid resetting a password before verifying identity. Review whether a sign-in issue is about DNS, time, account state, credentials or an existing token. Do not disable account protection or bypass authorization to clear a ticket.

## Practical exercise

In the isolated lab, confirm one approved practice account can be disabled and re-enabled. Verify its state before and after. Then use the final validation checklist to record the evidence supporting each course outcome.

## Chapter completion checklist

- [ ] Built an isolated VM lab and installed Windows Server.
- [ ] Deployed an AD domain and verified DNS.
- [ ] Created OUs, users and groups and joined CLIENT01.
- [ ] Tested shared folder access and verified the HR user policy.
- [ ] Can distinguish password, account state, DNS and policy issues.

## Official documentation

Reference links reviewed 2026-12-08.

- [Manage user accounts in AD Users and Computers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage-user-accounts-in-windows-server)
- [Active Directory security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
- [gpresult command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
