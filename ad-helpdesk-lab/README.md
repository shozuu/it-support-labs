# Windows Active Directory & IT Support Lab

A home lab simulation where I built a small company's Windows IT environment in VirtualBox and then supported it the way a helpdesk would: a Windows Server 2022 domain controller (AD DS, DNS, DHCP, file shares), a domain-joined Windows 11 workstation, department-based access control, Group Policy, and four documented support tickets.

![Lab topology](diagrams/topology.png)

## What this project demonstrates

| Area | Evidence |
|---|---|
| Directory services | Active Directory domain `adlab.test`, organizational units, users, security groups |
| Core network services | DNS and DHCP on the domain controller, and the client's dependence on them |
| Access control | Role-based access with security groups, share vs. NTFS permissions, least privilege |
| Group Policy | Domain password and lockout policy, group-targeted drive maps, USB storage block |
| Troubleshooting | `ipconfig`, `ping`, `nslookup`, `nltest`, `gpresult`, `w32tm` and PowerShell, working from the bottom up |
| Helpdesk workflow | Tickets with reported issue, investigation, root cause, resolution, verification, prevention |

## Lab environment

| Component | Configuration |
|---|---|
| Host | Laptop, Intel Core i5-11400H, 16 GB RAM, Oracle VirtualBox 7.2 |
| LAB-DC01 | Windows Server 2022 Standard Evaluation (Desktop Experience). AD DS, DNS, DHCP, file server. Static IP `192.168.50.10/24` |
| LAB-CLIENT01 | Windows 11 Enterprise Evaluation. Domain-joined workstation, IP from DHCP |
| Network | VirtualBox internal network `AD-LAB`, `192.168.50.0/24`, no gateway (isolated from the home network) |
| Domain | `adlab.test` (NetBIOS `ADLAB`), single forest and domain |

Full design, including the OU structure, groups, shares and GPOs: [docs/lab-design.md](docs/lab-design.md)

## Project phases

| Phase | Goal | Result |
|---|---|---|
| 1. Infrastructure foundation | Domain controller with DNS and DHCP, client joins the domain | Client gets its IP from DHCP, joins `adlab.test`, domain users sign in |
| 2. Identity and access | OUs, users, groups, department file shares | Each department opens only its own share; the other is denied |
| 3. Group Policy | Password and lockout policy, drive maps, USB block | All three verified with `gpresult`, PowerShell and the registry |
| 4. Helpdesk troubleshooting | Handle requests and blind incidents | One service request and three incidents resolved and documented |

How it was built: [docs/implementation.md](docs/implementation.md) · Every test and its result: [docs/testing-and-validation.md](docs/testing-and-validation.md)

## Helpdesk tickets

For each incident, a script on the domain controller introduced one of three possible faults at random, without revealing which, so each investigation started from the user's symptom alone.

| Ticket | Type | Reported issue | Root cause |
|---|---|---|---|
| [SR-001](tickets/SR-001-new-hire-onboarding.md) | Service request | New HR hire needs an account | N/A (onboarding) |
| [INC-001](tickets/INC-001-sales-share-access-denied.md) | Incident | "I can't open the Sales folder" | `Authenticated Users` removed from the Sales share permissions |
| [INC-002](tickets/INC-002-dhcp-scope-inactive.md) | Incident | "Nothing on the network works" | DHCP scope deactivated; client fell back to an APIPA address |
| [INC-003](tickets/INC-003-drive-map-gpo-link-disabled.md) | Incident | "My S: drive is gone" | Drive map GPO's link to the Employees OU disabled |

## Repository contents

```
├── README.md
├── docs/
│   ├── lab-design.md               environment, IP plan, OUs, groups, shares, GPOs, and why
│   ├── implementation.md           how Phases 1–3 were built
│   └── testing-and-validation.md   every test: expected vs. actual result
├── tickets/                        SR-001, INC-001, INC-002, INC-003
├── configs/                        exported settings: GPO report, AD, DHCP, DNS, permissions
├── diagrams/                       topology and AD structure (SVG + PNG)
└── screenshots/                    evidence, by phase and ticket
```

## Lessons learned

- **Verify, don't assume.** "I configured it" is weaker than "I tested it". Every step has a command or screenshot behind it, including the tests that are supposed to fail.
- **Test theories against evidence.** In all three incidents my first guess was wrong, and the evidence that disproved it (an S: drive still mapped, a ping that answered over IPv6, a `gpresult` filter reason) led to the real cause.
- **Check the things that check things.** My first fault-injection script reported success without changing anything, and a later one couldn't find the GPO because its name had a hidden trailing space (28 characters instead of 27). Scripts should identify objects by GUID, and a verification step must never treat "not found" as success.
- **Work from the bottom up.** IP configuration, connectivity, name resolution, then directory, permissions and policy.

## Limitations

- Evaluation licenses (Server 180 days, Windows 11 90 days); not a production environment.
- File shares are hosted on the domain controller, which a real company would avoid.
- The USB block was verified through `gpresult` and the registry, not with a physical USB drive.

## Related project

- [networking-labs](https://github.com/shozuu/networking-labs): Cisco Packet Tracer small-office network (VLANs, inter-VLAN routing, DHCP, ACLs, SSH, port security)
