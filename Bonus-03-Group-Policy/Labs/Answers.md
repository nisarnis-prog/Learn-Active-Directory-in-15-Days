# Exercise answers

1. Match the Details GUID to the SYSVOL Policies subfolder. The GUID identifies the object if it is renamed.

2. Use a single pilot account and deliberately opposing values for one registry policy. Record both baselines and verify the domain winner with an RSoP report.

3. Use Modeling to preview, Settings to inspect the source definition, and Results after the move to confirm actual behavior.

4. Use the link's Link Enabled toggle, then refresh and sign in as the same pilot user. Retain the object and compare before/after results.

5. Without loopback, both use the normal user list. The computer-OU user settings can differ where loopback is enabled.

6. Start with local/site/domain, then Pilot Users, then Kiosk. For the ordinary scalar setting, expect the applicable Kiosk GPO to win.

7. Record the inherited set before block, after block, and after enforcement. The enforced ancestor is eligible again even with the block in place.

8. Grant target user group Read and Apply, computer group Read, and approved editors only the delegated administrative rights they need.

9. CLIENT01 returns its workstation OS object. A domain controller does not satisfy ProductType = 1.

10. Use Update to change only the necessary properties. Use a scoped Delete during teardown, then verify absence.

11. Use Pilot PCs, a secured share and an authorized MSI. Record installer event, installed version, reboot requirement and validated uninstall.

12. Record the profile and required management path, change only the pilot rule, then compare profile, GPO report and connectivity.

13. Sign in as pilot and control users. Check mapping, test approved read access on F:, and inspect preference events if any result differs.

14. Import into staging and compare settings, references and identity with the original. Link only after approval and a recorded pilot test.

15. Capture expected versus actual behavior, result and events, scope and filter evidence, one controlled fix and before/after verification.
