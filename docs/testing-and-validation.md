# Testing and Validation

Every configuration in this lab was verified with a test. Tests marked **(negative)** check that something is correctly **blocked**. Evidence links go to the screenshot of the actual result.

## Phase 1 — Infrastructure foundation

| # | Test | Command / method | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 1.1 | Server identity and static IP | `hostname`, `ipconfig /all` | LAB-DC01, 192.168.50.10/24, DHCP off, DNS 192.168.50.10 | As expected | [screenshot](../screenshots/phase1/02-static-ip-verification.jpg) |
| 1.2 | AD DS and DNS services | `Get-Service NTDS,DNS` | Both Running | Both Running | [screenshot](../screenshots/phase1/04-adds-dns-verification.jpg) |
| 1.3 | DC locator record | `nslookup -type=SRV _ldap._tcp.dc._msdcs.adlab.test` | lab-dc01.adlab.test, port 389 | As expected | [screenshot](../screenshots/phase1/04-adds-dns-verification.jpg) |
| 1.4 | DC discovery from the DC | `nltest /dsgetdc:adlab.test` | LAB-DC01.adlab.test | As expected | [screenshot](../screenshots/phase1/04-adds-dns-verification.jpg) |
| 1.5 | DHCP authorized | `Get-DhcpServerInDC` | lab-dc01.adlab.test, 192.168.50.10 | As expected | [screenshot](../screenshots/phase1/05-dhcp-authorized.jpg) |
| 1.6 | DHCP scope and options | `Get-DhcpServerv4Scope`, `Get-DhcpServerv4OptionValue` | Active, .100–.150, DNS .10, domain adlab.test | As expected | [screenshot](../screenshots/phase1/06-dhcp-scope-options.jpg) |
| 1.7 | Client gets a DHCP lease | `ipconfig /all` on client | IP in .100–.150, DHCP/DNS server .10 | 192.168.50.100 | [screenshot](../screenshots/phase1/08-client-dhcp-dns.jpg) |
| 1.8 | Client → DC connectivity and DNS | `ping 192.168.50.10`, `nslookup lab-dc01.adlab.test` | Replies; resolves to .10 | As expected | [screenshot](../screenshots/phase1/08-client-dhcp-dns.jpg) |
| 1.9 | Domain membership | `Get-CimInstance Win32_ComputerSystem` | adlab.test, PartOfDomain True | As expected | [screenshot](../screenshots/phase1/10-dc-discovery-membership.jpg) |
| 1.10 | Time sync | `w32tm /query /source` | Client source: LAB-DC01 | As expected | [screenshot](../screenshots/phase1/11-time-sync.jpg) |
| 1.11 | Domain sign-in | `whoami`, `%LOGONSERVER%` | adlab\test-user1, \\LAB-DC01 | As expected | [screenshot](../screenshots/phase1/12-domain-user-signin.jpg) |

## Phase 2 — Identity and access management

| # | Test | Command / method | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 2.1 | Group membership and OU placement | `Get-ADGroupMember`, `Get-ADUser`, `Get-ADComputer` | Each user in own OU and group; client in Workstations | As expected | [screenshot](../screenshots/phase2/01-ous-users-groups.jpg) |
| 2.2 | Share permissions | `Get-SmbShareAccess -Name HR, Sales` | Authenticated Users Change, Administrators Full | Sales was Read, corrected to Change | Phase 2 notes |
| 2.3 | NTFS permissions | `Get-Acl` | Department group Modify, no Users, not inherited | As expected | [screenshot](../screenshots/phase2/02-ntfs-permissions.jpg) |
| 2.4 | HR user writes to HR | Create file in `\\LAB-DC01\HR` | Allowed | Allowed | [screenshot](../screenshots/phase2/04-hr-share-write.jpg) |
| 2.5 | **(negative)** HR user opens Sales | `\\LAB-DC01\Sales` | Denied | Denied | [screenshot](../screenshots/phase2/05-hr-denied-sales.jpg) |
| 2.6 | Sales user writes to Sales | Create file in `\\LAB-DC01\Sales` | Allowed | Allowed | [screenshot](../screenshots/phase2/06-sales-share-write.jpg) |
| 2.7 | **(negative)** Sales user opens HR | `\\LAB-DC01\HR` | Denied | Denied | [screenshot](../screenshots/phase2/07-sales-denied-hr.jpg) |
| 2.8 | Files land on the server | `Get-ChildItem C:\Shares\HR, C:\Shares\Sales` | Each file in its own folder | As expected | [screenshot](../screenshots/phase2/08-server-side-check.jpg) |

## Phase 3 — Group Policy management

| # | Test | Command / method | Expected | Actual | Evidence |
|---|---|---|---|---|---|
| 3.1 | Password/lockout policy on DC | `Get-ADDefaultDomainPasswordPolicy` | Min 10, max age 90, threshold 5, 15/15 min | As expected | [screenshot](../screenshots/phase3/02-password-policy-after.jpg) |
| 3.2 | Same policy seen by client | `net accounts /domain` | Same values | As expected | [screenshot](../screenshots/phase3/03-policy-client-view.jpg) |
| 3.3 | **(negative)** Lockout after 5 bad passwords | Sign-in attempts as hr.user1 | Account locked out | Locked out; DC: LockedOut True, BadLogonCount 5 | [screenshot](../screenshots/phase3/04-lockout-test.jpg) |
| 3.4 | Unlock | `Unlock-ADAccount` | LockedOut False, sign-in works | As expected | [screenshot](../screenshots/phase3/05-account-unlocked.jpg) |
| 3.5 | **(negative)** Weak password rejected | New-user password change (SR-001) | Rejected by policy | Rejected | [screenshot](../screenshots/tickets/SR-001/03-weak-password-rejected.jpg) |
| 3.6 | HR gets H: only | This PC, `net use`, `gpresult /r /scope user` | H: present, no S:, GPO applied | As expected | [screenshot](../screenshots/phase3/09-gpresult-hr.jpg) |
| 3.7 | Sales gets S: only | This PC, `net use`, `gpresult /r /scope user` | S: present, no H:, GPO applied | As expected | [screenshot](../screenshots/phase3/11-gpresult-sales.jpg) |
| 3.8 | USB GPO applied to workstation | `gpresult /r /scope computer` | CMP - Block USB Storage applied | As expected | [screenshot](../screenshots/phase3/14-gpresult-computer.jpg) |
| 3.9 | USB block in effect | Registry `RemovableStorageDevices\{53f5630d-…}` | Deny_Read 1, Deny_Write 1 | As expected | [screenshot](../screenshots/phase3/15-usb-registry.jpg) |

Not tested: a physical USB drive inside the VM (3.9 verifies the setting on the machine instead).

## Phase 4 — Incident verification

Each ticket's fix was verified as the user, with a regression check where relevant. Details are in each ticket.

| Ticket | Verification after the fix | Regression check |
|---|---|---|
| [SR-001](../tickets/SR-001-new-hire-onboarding.md) | New user forced to change password, H: mapped and writable | Sales share denied |
| [INC-001](../tickets/INC-001-sales-share-access-denied.md) | sales.user1 opens S: and creates a file | hr.user1 still denied on Sales |
| [INC-002](../tickets/INC-002-dhcp-scope-inactive.md) | Client back on 192.168.50.100, ping and H: work | Scope Active with free addresses |
| [INC-003](../tickets/INC-003-drive-map-gpo-link-disabled.md) | S: back for sales.user1, link enabled | Other employees' drives restored |
