# SR-001 — New hire onboarding

| Field | Value |
|---|---|
| Ticket ID | SR-001 |
| Type | Service Request |
| Opened / closed | 11/27/2026 / 11/27/2026 |
| Requester | HR Manager (HR) |
| Priority | Medium: has a deadline, nothing is broken |
| Status | Resolved |

## Reported issue

> "Maria Santos joins HR as an HR Assistant on Monday. Please set up her account so she can sign in and use the HR shared folder."

## Investigation

A new HR employee needs:
- an account in **Employees → HR**, so she receives every policy linked to Employees (including the H: drive map);
- membership in **GG-HR**, which gives both the HR folder permissions and the H: drive;
- nothing else (least privilege).

## Resolution

In Active Directory Users and Computers on LAB-DC01:

1. Created **maria.santos** (`firstname.lastname` convention) directly in `OU=HR,OU=Employees`, with a temporary password and **User must change password at next logon**, so after her first day only she knows her password.
2. Set **Title** `HR Assistant`, **Department** `HR`, and **Description** `HR Assistant - onboarded via SR-001`, so anyone can trace why the account exists.
3. Added her to **GG-HR**. Because access is role-based, this one membership gives her the HR folder and the H: drive.

![Account created](../screenshots/tickets/SR-001/01-account-created.jpg)
*maria.santos created in the HR OU, with the ticket number in her Description.*

## Verification

```powershell
Get-ADUser maria.santos -Properties Title, Department, Description, MemberOf, pwdLastSet, Enabled |
  Select-Object SamAccountName, DistinguishedName, Title, Department, Description, Enabled, pwdLastSet, MemberOf
```

Correct OU, details filled in, account enabled, member of GG-HR, and `pwdLastSet = 0`. That is how Windows stores "must change password at next logon".

![Account verified](../screenshots/tickets/SR-001/02-account-verified.jpg)
*Correct OU, details and GG-HR membership; pwdLastSet = 0 forces a password change.*

At her first sign-in on LAB-CLIENT01, Windows required a password change, and a weak password was rejected by the domain password policy from Phase 3:

![Weak password rejected](../screenshots/tickets/SR-001/03-weak-password-rejected.jpg)
*A weak password is rejected by the domain password policy.*

With a valid password, she got the **H:** drive and could create a file there. `\\LAB-DC01\Sales` was denied.

![H: drive](../screenshots/tickets/SR-001/04-h-drive-file.jpg)
*Maria's H: drive, with the file she created.*

![Sales denied](../screenshots/tickets/SR-001/05-sales-denied.jpg)
*Maria is denied access to the Sales share.*

## Notes

- Root cause: N/A (service request; nothing was broken).
- Account naming convention: `firstname.lastname`.
- The temporary password goes to the user separately from the username, never in the same message.
