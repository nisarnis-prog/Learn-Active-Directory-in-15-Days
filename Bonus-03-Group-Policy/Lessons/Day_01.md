# Day 01 | What Is Group Policy?

A GPO pairs an AD Group Policy Container, which holds metadata and permissions, with a Group Policy Template in SYSVOL, which holds files such as Registry.pol and scripts. The client reads applicable GPO information from a domain controller and invokes client-side extensions to apply settings. A GPO can exist with no links, and one GPO can be linked to several containers.

### Practical lab
1. On DC01, open GPMC and expand Forest > Domains > ad.example.com > Group Policy Objects.
2. Open an existing lab GPO and compare Details (unique ID and versions), Settings (definitions) and Scope (links and filtering).
3. Browse the domain SYSVOL Policies folder and match the GUID to its folder without editing anything.
4. On CLIENT01, capture a computer-scope baseline from an elevated prompt.

### Commands
```powershell
Get-GPO -All -Domain ad.example.com | Select-Object DisplayName, Id, GpoStatus
```

### Verify and recover
Expect a row per visible GPO. On CLIENT01, gpresult /scope computer /r lists applicable computer policies for the current result. This exercise reads settings, so there is nothing to roll back. Avoid directly editing either GPO component.
