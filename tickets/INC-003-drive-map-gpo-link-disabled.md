# INC-003 — "My S: drive is gone"

| Field | Value |
|---|---|
| Ticket ID | INC-003 |
| Type | Incident |
| Opened / closed | 12/02/2026 / 12/02/2026 |
| Requester | sales.user1 (Sales) |
| Priority | Medium, raised to High once it was clear every employee was affected |
| Status | Resolved |

> **Lab setup:** a script on LAB-DC01 introduced one of three Group Policy faults at random (user moved out of the Sales OU, the GPO's link to Employees disabled, or the GPO's User Configuration disabled). Because the drive map uses Reconnect, an existing S: drive would persist even after the GPO stopped applying, so `net use * /delete /y` was run as sales.user1 to simulate a profile reset. After that, only the GPO could bring the drive back.

## Reported issue

> "My S: drive is gone since this morning. I don't know the folder's network address, and I just want my drive back."

## Investigation

**Reproduce.** After a restart, signed in as sales.user1: no S: drive. But `\\LAB-DC01\Sales` still opened through Win + R, with read and write access. So permissions and the network were fine; only the drive mapping was missing.

![S: missing](../screenshots/tickets/INC-003/01-s-drive-missing.jpg)
*The S: drive is missing for sales.user1.*

![UNC works](../screenshots/tickets/INC-003/02-unc-works.jpg)
*The Sales folder still opens through its UNC path.*

**First theory:** a network discovery problem.

**Group Policy checks on the client:**

```cmd
whoami /groups | findstr GG
gpupdate /force
gpresult /r /scope user
```

| Check | Result | Meaning |
|---|---|---|
| `whoami /groups` | GG-Sales present | The drive's targeting condition is met |
| gpresult: user DN | `CN=Sales User1,OU=Sales,OU=Employees,…` | The user is still in the right OU |
| gpresult: Applied GPOs | N/A | The drive map GPO isn't applying |
| gpresult: filtered out | `USR - Department Drive Maps` → **Disabled (Link)** | The GPO reaches the OU, but its link is switched off |

The filter reason disproved the network discovery theory: this was a Group Policy problem.

![gpresult](../screenshots/tickets/INC-003/03-gpresult-disabled-link.jpg)
*gpresult: the drive map GPO filtered out with "Disabled (Link)".*

**Confirm on the DC.** In Group Policy Management, the **Employees** OU showed `USR - Department Drive Maps` with **Link Enabled: No**. The link is on Employees, the parent of HR and Sales, so **every employee** had lost their drive, not just the user who reported it.

![Link disabled](../screenshots/tickets/INC-003/04-link-disabled.jpg)
*Group Policy Management: the drive map link on Employees is disabled.*

## Root cause

The link between **USR - Department Drive Maps** and the **Employees** OU was disabled, so the GPO stopped applying to every user under Employees (HR and Sales).

## Resolution

Re-enabled the link: Group Policy Management → Employees → right-click `USR - Department Drive Maps` → **Link Enabled**.

![Enable link](../screenshots/tickets/INC-003/05-enable-link.jpg)
*Re-enabling the link.*

## Verification

```powershell
(Get-GPInheritance -Target "OU=Employees,DC=adlab,DC=test").GpoLinks | Select-Object DisplayName, Enabled
```

![Link enabled](../screenshots/tickets/INC-003/06-link-enabled.jpg)
*Get-GPInheritance confirms the link is enabled.*

After signing in again, sales.user1 had S: back, and other employees got their drives back too.

![S: restored](../screenshots/tickets/INC-003/07-s-drive-restored.jpg)
*S: is back for sales.user1 after the fix.*

## Prevention / notes

- Log and review changes to GPO links, and limit who can edit Group Policy.
- `gpresult` is the first tool for "a policy stopped working": the filtered-out reason points straight at the cause.

| Filter reason | Meaning |
|---|---|
| Disabled (Link) | The OU's link to the GPO is turned off |
| Disabled (GPO) | The GPO, or its User/Computer half, is turned off |
| Denied (Security) | The user can't apply the GPO (security filtering) |
| Not Applied (Empty) | The GPO has no settings for this part (normal) |

- The drive didn't disappear on its own because the **Update** action never removes drives. Enabling *"Remove this item when it is no longer applied"* (Common tab) would change that.
- Side finding during setup: the GPO's name had a hidden trailing space (28 characters instead of 27), which made scripts unable to find it by name. It was found by printing the name with its character codes. Scripts should identify GPOs by GUID.
