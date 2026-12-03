# Lab Design

This document describes what the lab environment looks like and why it was designed this way. How it was built is in [implementation.md](implementation.md).

## Environment

| Component | Configuration |
|---|---|
| Host | Laptop, Intel Core i5-11400H, 16 GB RAM, Oracle VirtualBox 7.2 |
| LAB-DC01 | Windows Server 2022 Standard Evaluation (Desktop Experience), 4 GB RAM, 2 vCPU, 55 GB dynamic disk |
| LAB-CLIENT01 | Windows 11 Enterprise Evaluation, 4 GB RAM, 2 vCPU, 70 GB dynamic disk, EFI + TPM 2.0 + Secure Boot |
| Virtual network | Internal Network `AD-LAB` |

![Lab topology](../diagrams/topology.png)

**Why an internal network:** it works like a private virtual switch. Only VMs attached to the same network name can talk to each other, and nothing reaches the home network. The server runs its own DHCP service, and a bridged adapter could have let it hand out addresses on the real home network. NAT was used only temporarily, for installation and activation.

## IP addressing

| Item | Value | Notes |
|---|---|---|
| Subnet | `192.168.50.0/24` | Isolated, no default gateway |
| LAB-DC01 | `192.168.50.10` (static) | A domain controller needs an address that never changes |
| DNS server (for all machines) | `192.168.50.10` | Domain members must use the DC's DNS to find the domain |
| DHCP scope `ADLAB-Clients` | `192.168.50.100`–`192.168.50.150` | Kept well away from the server's static address |
| DHCP options | 006 DNS `192.168.50.10`, 015 domain `adlab.test` | No 003 router, since there is no gateway |
| Lease | 8 days (default) | |
| LAB-CLIENT01 | `192.168.50.100` (DHCP) | |

## Domain

| Item | Value |
|---|---|
| Forest / domain | `adlab.test`, single forest and domain |
| NetBIOS name | `ADLAB` |
| Functional level | Windows Server 2016 |
| DC roles | AD DS, DNS (installed during promotion), Global Catalog |

`.test` is reserved for testing, so it can never clash with a real internet domain.

## Naming conventions

| Object | Convention | Example |
|---|---|---|
| Servers / workstations | `LAB-<role><number>` | `LAB-DC01`, `LAB-CLIENT01` |
| User accounts | `firstname.lastname` (test accounts: `<dept>.user<n>`) | `maria.santos`, `hr.user1` |
| Security groups | `GG-<department>` (GG = Global Group) | `GG-HR`, `GG-Sales` |
| GPOs | `USR -` for user settings, `CMP -` for computer settings | `USR - Department Drive Maps` |
| Tickets | `SR-` service request, `INC-` incident, numbered in order | `SR-001`, `INC-003` |

## Organizational units

![AD structure and GPO links](../diagrams/ad-structure.png)

| OU | Contains | Why it exists |
|---|---|---|
| `Employees` | `HR` and `Sales` OUs | User policies linked here reach every employee |
| `Employees\HR` | `hr.user1`, `maria.santos` | Department-level organization |
| `Employees\Sales` | `sales.user1` | Department-level organization |
| `Groups` | `GG-HR`, `GG-Sales` | Groups kept in one place, easy to find and audit |
| `Workstations` | `LAB-CLIENT01` | Computer policies (USB block) target workstations, not the DC |

LAB-CLIENT01 was moved out of the default `Computers` **container**, because a GPO can only be linked to an OU, not to a container.

**OU vs. group:** the OU decides where an account lives and which policies apply to it. The security group decides what the account can access. `hr.user1` opens the HR folder because it is in `GG-HR`, not because it sits in the HR OU.

## Security groups

| Group | Scope / type | Members | Grants |
|---|---|---|---|
| `GG-HR` | Global / Security | `hr.user1`, `maria.santos` | Modify on `C:\Shares\HR`, H: drive map |
| `GG-Sales` | Global / Security | `sales.user1` | Modify on `C:\Shares\Sales`, S: drive map |

Access is always granted to a group, never to an individual user. Onboarding, offboarding and department changes only change group membership.

## File shares

| Share | Path | Share permissions | NTFS permissions |
|---|---|---|---|
| `\\LAB-DC01\HR` | `C:\Shares\HR` | Authenticated Users: Change · Administrators: Full | GG-HR: Modify · SYSTEM, Administrators: Full · CREATOR OWNER · inheritance disabled, `Users` removed |
| `\\LAB-DC01\Sales` | `C:\Shares\Sales` | Authenticated Users: Change · Administrators: Full | GG-Sales: Modify · SYSTEM, Administrators: Full · CREATOR OWNER · inheritance disabled, `Users` removed |

**Share vs. NTFS:** over the network, a user must be allowed by **both** layers, and the stricter one wins. The share layer is kept broad (any signed-in user) and NTFS does the real filtering, so access is managed in one place.

**Modify, not Full Control:** employees can create, edit and delete files, but can't change permissions or take ownership (least privilege).

*In a real company, file shares would live on a dedicated file server. They are on the DC here only because this is a two-VM lab.*

## Group Policy

| GPO | Linked to | Settings | Why there |
|---|---|---|---|
| Default Domain Policy | `adlab.test` | Password: min length 10, complexity, max age 90 days, min age 1 day, history 24 · Lockout: 5 attempts, 15 min duration, 15 min reset | Password and lockout policies for domain accounts only take effect from a GPO linked to the domain |
| `USR - Department Drive Maps` | `Employees` | User Configuration → Preferences → Drive Maps: H: → `\\LAB-DC01\HR` (targeted to GG-HR), S: → `\\LAB-DC01\Sales` (targeted to GG-Sales), action Update | A mapped drive belongs to the user, so it is linked where the user accounts are |
| `CMP - Block USB Storage` | `Workstations` | Computer Configuration → Administrative Templates → System → Removable Storage Access: Removable Disks deny read + deny write | Applies to the workstation whoever signs in; the DC is not in this OU |

"Removable Disks" was chosen over "All Removable Storage classes", which would also block the CD/DVD drive the VMs need.
