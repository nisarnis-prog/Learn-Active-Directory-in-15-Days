# Day 11 — Join a Computer to the Domain

Prepared by Nisar Muhammad

![Approved daily poster](../Posters/Day_11_Join_A_Computer_To_The_Domain.png)

## Learning objectives

Join CLIENT01 to ad.example.com and verify the first HR domain sign-in.

## Prerequisites

Windows 11 Pro on CLIENT01. Confirm DC01 is reachable and preferred DNS is 192.168.50.10. Use an administrator on CLIENT01 and separately authorized domain-join credentials. Windows Home cannot join a traditional AD DS domain.

## Concept and example

Joining establishes a computer identity and trust with the domain. This allows the PC to use centralized authentication and supported management. A computer account and the employee's account are distinct. The account used to authorize the join is not the regular account used to sign in afterward.

## Implementation walkthrough

1. From CLIENT01 run `ipconfig /all`, both Day 07 DNS queries, and `nltest /dsgetdc:ad.example.com`. Confirm you can discover DC01. Check the clock and time zone before continuing.
2. Press Win + R → `sysdm.cpl` → Computer Name → Change. Under Member of choose Domain. Enter `ad.example.com` and select OK.
3. Enter authorized domain-join credentials when prompted. If Windows confirms the join, dismiss the message and restart CLIENT01.
4. At the Windows sign-in screen choose Other user and enter `AD\hr.user` or its UPN. Enter the temporary password, then follow the password-change prompt. Sign in with the new password. Use domain administrator credentials only for authorized administrative work.
5. Open Command Prompt and run `whoami`. It should show the HR account, for example `ad\hr.user`. Check Computer Name in System Properties and confirm Domain is ad.example.com. On DC01 verify that the computer object exists in the expected default Computers container unless delegation or a pre-staged object changes its location.

## Expected results and verification

CLIENT01 is joined to ad.example.com. The HR domain user has a working Windows profile and completed the password change. A new domain sign-in requires working controller connectivity.

## Common mistakes and troubleshooting

Check that you joined the DNS domain name, not just AD. If the join fails, review DNS discovery, time, Windows edition and your join rights. A stale computer object or reuse restrictions can block a join even when a controller responds. See the troubleshooting resource before making account changes.

## Practical exercise

Record membership and sign-in identity separately. Explain why whoami alone cannot verify which domain the PC belongs to.

## Chapter completion checklist

- [ ] CLIENT01 shows ad.example.com as its domain.
- [ ] AD\hr.user signed in and changed the temporary password.

## Official documentation

Reference links reviewed 2026-12-08.

- [Join a computer to a domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain)
- [Troubleshoot domain join failures](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance)
- [Netjoin domain join hardening and account reuse](https://support.microsoft.com/en-us/topic/kb5020276-netjoin-domain-join-hardening-changes-2b65a0f3-1f4c-42ef-ac0f-1caaf421baf8)
- [Locate Active Directory domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [Windows Time service tools and settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)

[Course roadmap](../README.md#15-day-roadmap) · [Lab configuration](../Resources/Lab_Configuration.md) · [Troubleshooting](../Resources/Troubleshooting_Guide.md)
