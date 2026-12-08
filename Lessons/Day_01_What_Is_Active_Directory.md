# Day 01 — What is Active Directory?

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_01_What_Is_Active_Directory.png)

## Learning objectives

Explain why a company needs a directory, distinguish authentication from authorization, and name what administrators manage centrally.

## Prerequisites

None. A Windows computer is helpful for observation. No installation or account changes are required.

## Concept and example

Active Directory Domain Services (AD DS) is Microsoft's directory service for managing users, computers and related information in a Windows domain. A domain is an administrative area with centrally managed accounts. Imagine Demo Company has employees in HR, Finance and IT. Its support team can create one account for a new employee and manage where that account has access. The employee's account is independent of the desk they use.
Authentication checks who is signing in. Authorization decides what that identity may do. A successful sign-in does not grant access to every shared file. Users, computers and groups are directory objects. Group Policy can apply supported settings to users and computers under central administration.

## Implementation walkthrough

1. Identify a person, a Windows computer and a shared resource in the poster. Trace the difference between recognizing the person and deciding whether they may open the resource.
2. On a Windows computer you are authorized to use, open Start → Settings → Accounts → Your info to observe the currently signed-in account. On a fresh Windows installation this might be a local or Microsoft account.
3. Open Start, search for Command Prompt, and run `whoami`. Read the part before and after the backslash. It shows the current security context. Interpret it alongside the domain membership check on Day 02.

## Expected results and verification

Explain in one sentence why a helpdesk could create a user centrally yet still restrict access to the Finance share. Confirm that your Windows identity observation changed no settings.

## Common mistakes and troubleshooting

A folder, a user account and a PC are different resources. Do not infer AD membership from a work email address, or from the display name shown in Settings. If your display name differs from the command output, compare the sign-in context and the account name separately.

## Practical exercise

Draw the three people and resources in Demo Company. Mark where a password reset would be handled and who should approve access to an HR folder.

## Chapter completion checklist

- [ ] I can explain AD DS, authentication and authorization.
- [ ] I can identify a user object and a computer object.

## Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Windows authentication and account stores](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/credentials-processes-in-windows-authentication)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
