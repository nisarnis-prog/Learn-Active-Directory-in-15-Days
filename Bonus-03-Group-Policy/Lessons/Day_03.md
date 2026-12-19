# Day 03 | Group Policy Management Console

GPMC separates object inventory from linked views. Group Policy Results queries actual processing for a computer and user. Group Policy Modeling predicts a result based on proposed membership and OU placement. Each tool answers a different operational question.

### Practical lab
1. On Server Manager select Add Roles and Features > Features > Group Policy Management, or add RSAT Group Policy Management Tools on Windows 11.
2. Open gpmc.msc. Inspect the domain and Pilot Users OU.
3. Open Group Policy Objects, select a GPO, and inspect Scope, Details, Settings and Delegation.
4. Run the Group Policy Results Wizard for CLIENT01 after a pilot sign-in. Save the resulting report.

### Commands
```powershell
Get-GPOReport -All -Domain ad.example.com -ReportType Html -Path C:\Lab\GpoInventory.html
```

### Verify and recover
Create C:\Lab first. The command writes an HTML file locally and reads directory policy. Compare a definition with the actual result. Protect reports because they reveal scope and configuration. Remove only the exported lab report when finished.

### Operational supplement: Administrative Templates and Central Store
ADMX files define registry-based policy options. ADML files provide localized labels and explanations. They are editor definitions; installing new templates alone does not configure endpoints.

1. In an isolated lab, select the approved Windows 11 template release from Microsoft and extract its matching ADMX and language folders to a staged folder. Record the release and required locales.
2. Back up the current store and inspect vendor templates that must be retained. Use \\ad.example.com\SYSVOL\ad.example.com\Policies\PolicyDefinitions as the active domain Central Store. When replacing an existing store, schedule a change and stage alongside it before switching the folder name.
3. Confirm files replicate and open GPMC against a test DC or administration station. Verify expected categories, required locales and existing policy settings. Test support on the target OS before configuring a newly exposed setting.
4. If schema errors or language mismatches occur, restore the known-good staged folder, allow replication and reopen the editor. Do not overwrite C:\Windows\PolicyDefinitions with Central Store deployment packages.
