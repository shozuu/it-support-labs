# INC-001 — "I can't open the Sales folder"

| Field | Value |
|---|---|
| Ticket ID | INC-001 |
| Type | Incident |
| Opened / closed | 11/30/2026 / 11/30/2026 |
| Requester | sales.user1 (Sales) |
| Priority | High: the user can't work, and there's a 2 PM deadline |
| Status | Resolved |

> **Lab setup:** a script on LAB-DC01 introduced one of three possible faults at random (user removed from GG-Sales, GG-Sales removed from NTFS, or Authenticated Users removed from the share) without revealing which.

## Reported issue

> "Since this morning I can't open the Sales folder. It was working yesterday. I need my files for a client meeting at 2 PM."

## Investigation

**Reproduce.** After restarting LAB-CLIENT01 for a clean session, I signed in as sales.user1: **"You do not have permission to access \\\\LAB-DC01\\Sales"**, while the **S: drive was still mapped**.

![Reproduced](../screenshots/tickets/INC-001/01-reproduced.jpg)
*Reproduced as sales.user1: access denied, while S: is still mapped.*

**First theory:** the user had been removed from GG-Sales, which would take away their NTFS access.

**Check the layers.** In the Sales folder's advanced security settings on LAB-DC01, the **Share** tab listed only **Administrators**. To confirm what it *should* be, I compared it with the HR share, which was working: there, **Authenticated Users** has **Change**.

![Share permissions](../screenshots/tickets/INC-001/02-share-permissions.jpg)
*Sales share permissions: only Administrators; Authenticated Users is missing.*

**Test the first theory:**

```powershell
Get-ADGroupMember -Identity "GG-Sales" | Select-Object SamAccountName    # sales.user1 still listed
Get-SmbShareAccess -Name Sales                                           # only Administrators
(Get-Acl C:\Shares\Sales).Access | Select-Object IdentityReference, FileSystemRights   # GG-Sales: Modify
```

The first theory was **disproved**: sales.user1 was still in GG-Sales. The S: drive pointed the same way, since it only appears for GG-Sales members. NTFS was unchanged too.

| Layer | Finding |
|---|---|
| Group membership | sales.user1 in GG-Sales, correct |
| NTFS | GG-Sales: Modify, correct |
| Share | Only Administrators; **Authenticated Users missing** |

## Root cause

`Authenticated Users` was removed from the Sales **share** permissions. Over the network, a user must be allowed at **both** the share and NTFS layer. With no share permission, every non-admin user was refused at the share before NTFS was checked.

## Resolution

Re-added **Authenticated Users: Change** on the Sales share (folder Properties → Sharing → Advanced Sharing → Permissions), matching the original design.

![Fix](../screenshots/tickets/INC-001/03-fix.jpg)
*Authenticated Users re-added to the Sales share with Change.*

## Verification

- Share tab: Authenticated Users **Change**, Administrators **Full Control**, matching the HR share.
- After a restart, sales.user1 opened S: and created `inc-001-fixed.txt`.
- **Regression check:** hr.user1 is still denied on `\\LAB-DC01\Sales`, so NTFS still restricts the folder to GG-Sales.

![Verified](../screenshots/tickets/INC-001/04-verified.jpg)
*After the fix: sales.user1 creates inc-001-fixed.txt on S:.*

## Prevention / notes

- Keep a documented baseline of each share's share and NTFS permissions, and compare after any change (`Get-SmbShareAccess` and `Get-Acl` can be scripted for this).
- Limit who can change share permissions.
- Comparing with a known-good configuration (the HR share) was the fastest way to see what was missing.
- Permission changes may not show until the user signs out and back in, because group memberships are read into the sign-in token.
