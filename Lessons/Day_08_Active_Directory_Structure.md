# Day 08 — Active Directory Structure

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_08_Active_Directory_Structure.png)

## Learning objectives

Explain forest, tree, domain and Organizational Unit (OU). Identify their relationship in the course lab.

## Prerequisites

Days 06–07 completed. Use DC01 with an authorized account that can read the directory.

## Concept and example

A forest is the top-level Active Directory structure and its security boundary. One or more domains with a contiguous DNS naming hierarchy form a tree. A domain is a partition of the directory and a scope for administration. An Organizational Unit is a container inside a domain. It groups objects to help administrators organize them, delegate a task or target Group Policy. An OU is not a security boundary.
Demo Company's practice environment has one forest, one tree and one domain named ad.example.com. The HR, Finance and IT labels represent planned OUs at this stage. A tree with a child domain might use a name such as a department subdomain, but this lab needs none.

## Implementation walkthrough

1. On DC01 press Win + R, enter `dsa.msc`, and select OK. This opens Active Directory Users and Computers (ADUC). You can also find it under Server Manager → Tools.
2. Expand ad.example.com. Identify the built-in containers and the Domain Controllers OU. Do not move objects or change properties.
3. Draw the single forest containing one tree and one domain. Place the three planned departmental OUs under that domain. Label the forest as the security boundary and the OUs as organization and administration scopes.

## Expected results and verification

The domain appears in the console. The approved departmental OUs are still planned. If some objects already exist from a practice attempt, verify your lab history before redoing creation.

## Common mistakes and troubleshooting

OU placement does not grant access to a folder. A container such as Users is not necessarily an OU. When unsure, check the object's Properties and location or use the documented OU creation workflow on Day 09.

## Practical exercise

Draw a simple hierarchy showing where an HR user would live. Explain why the shared folder's permissions are a separate decision.

## Chapter completion checklist

- [ ] I can explain all four terms and locate ad.example.com.
- [ ] I can account for the three OUs planned for Day 09.

## Official documentation

Reference links reviewed 2026-12-08.

- [Active Directory logical model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model)
- [Active Directory Domain Services overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
