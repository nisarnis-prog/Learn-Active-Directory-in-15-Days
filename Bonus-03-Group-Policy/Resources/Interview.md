# Interview questions and answers

### 01 | Why can the same GPO reach several OUs?
Each link points to the same object. Editing that object changes the settings for every applicable link, so inspect all links before editing.

### 02 | Where are policy files kept?
SYSVOL holds the template. AD holds the container and metadata. Both components must be available and consistent for reliable processing.

### 03 | Who applies the setting?
The client-side extension evaluates and applies settings on the target. A DC provides directory information and files, and does not push each desktop setting.

### 04 | When is local policy useful?
On standalone machines or during isolated exploration. A per-machine editor becomes difficult to maintain and audit at fleet scale.

### 05 | Why can gpedit show one value while the desktop behaves differently?
It shows the local definition. An applicable domain GPO can provide the effective value for the same setting.

### 06 | Which console reviews domain links?
Use GPMC. Local gpedit edits local policy and cannot report the domain's link topology.

### 07 | How do Settings and Results differ?
Settings lists configured items in one GPO. Results shows what the target processed and can identify the winning GPO.

### 08 | What is Modeling useful for?
It predicts how a move or group change could affect scope. Actual Results remain the verification after deployment.

### 09 | Why use GUIDs in change records?
Names are editable and can be confused. GUIDs keep inventory and backup records tied to the original object.

### 10 | Can an unlinked GPO have configured settings?
Yes. It is useful for staging. The object can be reviewed and backed up before it enters any target's scope.

### 11 | Does unlinking delete the GPO?
No. It removes one relationship. Other links continue to refer to the object.

### 12 | Why test an actual sign-in after gpupdate?
Shell behavior and extensions may need foreground processing or a new user shell. A successful background refresh alone is an incomplete verification.

### 13 | What determines normal user scope?
The user account's site/domain/OU context, subject to applicable filtering and policy rules. A user's computer OU does not ordinarily replace that list.

### 14 | When is Replace appropriate?
For isolated special-use machines whose session experience should derive from computer placement. Test with pilot and support accounts.

### 15 | What does Merge change?
It processes the normal user list, then the computer-scope user list. A later applicable conflicting setting can take precedence.

### 16 | Does LSDOU mean every later setting wins?
No. Extension-specific merge behavior, link enforcement and filtering affect the practical result.

### 17 | What does Link Order 1 mean?
It is the highest default precedence at that one container. It does not by itself override an enforced ancestor.

### 18 | Why use a child OU for testing?
It isolates the test and makes scopes easy to compare. Placement must be separated from filtering when diagnosing the results.

### 19 | Does Block Inheritance disable a directly linked GPO?
No. The block applies to ordinary inherited links. Local links and enforced inherited links can still apply.

### 20 | Does enforcement bypass security or WMI filtering?
No. The GPO still has to be applicable to the target and pass the relevant checks.

### 21 | Why be cautious with enforcement?
It reduces local control and complicates recovery. Use scope and measured exception design before deciding to enforce.

### 22 | Why can a user GPO fail even if the user has Apply?
The computer needs to read the GPO when retrieving user policy. Add the needed computer Read permission without granting unnecessary Apply.

### 23 | How do GpoEdit and GpoApply differ?
GpoEdit administers settings. Read and Apply determine whether a target processes policy.

### 24 | Why use a new sign-in after adding a user to a group?
The existing sign-in token may lack the new membership. A fresh session helps verify the intended authorization state.

### 25 | Does ProductType 1 identify Windows 11 exclusively?
No. It identifies a workstation OS, including other Windows client versions.

### 26 | Where is WMI filtering evaluated?
On the target machine. Checking a query on the administrator workstation is useful only when that workstation represents the target.

### 27 | Can a WMI filter be shared?
Yes. Check all GPO associations before altering it, as changes can affect many scopes.

### 28 | What is the difference between Update and Replace?
Update changes specified properties; Replace may delete then recreate the item. For mapped drives, recreating can briefly disconnect users.

### 29 | What is item-level targeting?
A condition for a single preference item after the GPO is in scope, whereas security filtering controls eligibility of the GPO.

### 30 | Can a preference survive unlinking?
Yes. Plan explicit removal or supported cleanup options rather than assuming reversal.

### 31 | Why use a UNC path?
The computer accesses files from the network at startup. A drive letter mapped for a user is unavailable to that machine context.

### 32 | Which permissions are required?
Allow target machine accounts to read through both share and NTFS ACLs. Restrict write access to package maintainers.

### 33 | Why verify a publisher signature or source?
System-level installation of a substituted package carries high impact. Secure the share and verify exactly what the client installs.

### 34 | Where do domain lockout settings belong?
In the domain-account policy model at domain scope, or in eligible fine-grained configuration. An OU-level member computer policy affects local account settings.

### 35 | Why should firewall pilots preserve console access?
A bad rule can lock out remote administration. Console availability lets you restore the planned configuration without opening broader network access.

### 36 | Why test both normal and admin accounts?
It checks the intended restriction and continuity of authorized support access with realistic identities.

### 37 | Why does a mapping succeed but opening the drive fails?
A preference can create a mapping while share and NTFS ACLs still deny content access. Test as the actual user.

### 38 | Should printer policies lower driver security to avoid prompts?
Keep the protection. Stage an approved driver with authorized administrator involvement and validate deployment with a standard user.

### 39 | When should scripts be idempotent?
Always design repeated startup or logon runs to produce the same intended state. Repeated execution should not duplicate files or accumulate unwanted changes.

### 40 | How do Import and Restore differ?
Import puts backed-up settings into an existing chosen target. Restore is for recovering the originally backed-up GPO in its original domain.

### 41 | Why record links independently?
A link is associated with a container. A GPO backup alone cannot reconstruct the intended deployment topology.

### 42 | What might need a migration table?
References to groups and UNC paths can differ in the destination domain. Review or translate those before linking.

### 43 | How do you distinguish a denied GPO from a losing setting?
First use the applied/denied list. An applied GPO can lose an individual conflict, so inspect setting-level winning GPO where reported.

### 44 | Which evidence helps isolate transient failures?
Time-stamped result and operational events, client/DC identity, versions and the exact account and context. Compare with a working peer.

### 45 | Does gpupdate fix every deployment problem?
No. It requests processing; it does not fix a wrong OU, access denial, bad filter, missing SYSVOL file or required foreground event.

### 46 | Why version a Central Store?
It separates editor schema upgrades from policy rollout. Preserve the known-good ADMX/ADML set and validate language files and editor behavior before switching.

### 47 | What should you compare during SYSVOL diagnosis?
Compare reachability, the relevant policy folder and version information for the DC the client contacted. Compare with a known healthy DC before changing policy.

### 48 | Why avoid testing with Domain Admin?
An elevated administrator may bypass real limitations or receive different policies. Validate with the actual pilot identity and use authorized elevation only for management.

### 49 | What does invoking a remote policy update prove?
It schedules or requests processing. Collect GP results and extension events from the target to establish whether settings applied.

### 50 | When is a GPO backup insufficient for rolling back?
When deployment links, external packages, scripts or settings with persistent effects changed. Preserve external dependencies and plan a verification and cleanup pass.
