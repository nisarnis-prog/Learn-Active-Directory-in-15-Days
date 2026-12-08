# Day 03 — What is a Domain Controller?

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_03_What_Is_A_Domain_Controller.png)

## Learning objectives

Identify the role of a domain controller, trace a domain sign-in, and explain why production designs use redundancy.

## Prerequisites

Days 01–02. No domain controller or domain is needed for today's exercise.

## Concept and example

A domain controller (DC) is a server that runs AD DS and holds a copy of the directory. AD DS is the service. During a typical online domain sign-in, a joined computer finds a controller, sends an authentication request and receives the information Windows needs to establish the session. Domain Name System (DNS) helps it locate the controller. Day 07 explains how.
If a company has a single controller and it becomes unreachable, users may lose access to services that need live domain validation. Windows can sometimes sign in using cached information for a previously signed-in user, depending on local policy and the state of the account information. A cached desktop session is not proof of working access to domain resources.

## Implementation walkthrough

1. Draw three boxes for the person, their Windows PC, and DC01. Put the account on the directory side and the sign-in prompt on the PC side.
2. Trace a typical online sign-in. Mark the lookup for a controller, the request to verify the account, and the result.
3. Imagine DC01 is temporarily unavailable. Identify a first sign-in and a previously used account as two different test cases. Explain why neither case guarantees access to a protected share.

## Expected results and verification

You can distinguish a domain controller from a file server and explain why a production domain normally has at least two controllers on separate failure domains. This course uses one controller to keep the isolated lab small.

## Common mistakes and troubleshooting

Do not treat a functioning desktop as evidence that the domain is reachable. Check the account context, DNS settings and controller discovery on Day 11 or Day 15 before changing anything.

## Practical exercise

Explain what a support technician learns from “I can sign in but cannot open the share.” Name one observation that would distinguish a cached session from a current domain connection.

## Chapter completion checklist

- [ ] I can explain what a DC does and why more than one is used in production.
- [ ] I understand why cached sign-in and live access can behave differently.

## Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Cached domain sign-in](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/cached-domain-logon-information)
- [Virtualized domain controller deployment and redundancy](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/virtualized-domain-controller-deployment-and-configuration)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
