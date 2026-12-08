# Day 02 — Workgroup vs Domain

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_02_Workgroup_vs_Domain.png)

## Learning objectives

Compare local accounts with domain accounts and inspect Windows membership without changing it.

## Prerequisites

Day 01 and access to a Windows computer you may inspect. No administrator privileges are needed for the observation.

## Concept and example

A workgroup is a simple arrangement in which each PC manages its own local accounts. Creating the same name on two PCs still creates two identities. In a domain, Windows can use a centrally managed domain account on authorized computers. Domain-joined computers still support local accounts. A domain does not automatically make every computer or share accessible.
Demo Company could keep a local account for servicing a single PC. It uses a domain account for an HR employee who needs approved resources from several managed PCs.

## Implementation walkthrough

1. Press Win + R, enter `sysdm.cpl`, and select OK. The System Properties window opens.
2. Open the Computer Name tab. Locate Full computer name and the Workgroup or Domain value. Write down the category for this exercise without copying organizational names into public notes.
3. Open Command Prompt and run `whoami`. Compare the current sign-in identity with the membership status. Close System Properties without selecting Change.

## Expected results and verification

A new standalone lab PC typically shows a workgroup. A joined computer shows a domain even when a local user is signed in. Confirm you can distinguish membership from the account currently in use.

## Common mistakes and troubleshooting

A computer name identifies a computer. A workgroup label does not create a centrally managed account. If the Run dialog is unavailable, search Windows for `sysdm.cpl` or try Settings → System → About for a read-only overview. Managed devices may hide membership controls.

## Practical exercise

Explain how a password change for an employee would be handled on two workgroup PCs with separate accounts and on two domain-joined PCs using one domain identity.

## Chapter completion checklist

- [ ] I observed the Computer Name tab without changing membership.
- [ ] I can describe why identical local usernames can be different identities.

## Official documentation

Reference links reviewed 2026-12-08.

- [Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
- [Windows authentication and account stores](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/credentials-processes-in-windows-authentication)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
