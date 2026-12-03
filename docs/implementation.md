# Implementation

How the lab was built, phase by phase. Design decisions are explained in [lab-design.md](lab-design.md); the full list of tests is in [testing-and-validation.md](testing-and-validation.md).

- [Phase 1 — Infrastructure foundation](#phase-1--infrastructure-foundation)
- [Phase 2 — Identity and access management](#phase-2--identity-and-access-management)
- [Phase 3 — Group Policy management](#phase-3--group-policy-management)

---

## Phase 1 — Infrastructure foundation

**Goal:** a working Windows domain, where a client gets its network settings automatically, joins the domain and signs in with a domain account.

### 1.1 Windows Server installation

I updated my existing VirtualBox to 7.2, downloaded the Windows Server 2022 evaluation ISO from Microsoft's Evaluation Center, and created the VM **LAB-DC01** (4 GB RAM, 2 vCPU, 55 GB dynamically allocated disk) with unattended installation turned off. I installed **Windows Server 2022 Standard Evaluation (Desktop Experience)** for the graphical admin tools. The VM used NAT during installation for internet access.

![Windows Server installed](../screenshots/phase1/01-server-installed.jpg)
*Windows Server 2022 installed, with Server Manager open.*

### 1.2 Server identity and network

I renamed the computer to `LAB-DC01` inside Windows (the VirtualBox VM name and the Windows computer name are separate settings), moved the adapter to the internal network `AD-LAB`, and set a static IP:

| Setting | Value |
|---|---|
| IP address / mask | `192.168.50.10` / `255.255.255.0` |
| Default gateway | none (no router on AD-LAB) |
| Preferred DNS | `192.168.50.10` (the server itself, the future DNS server) |

```cmd
hostname
ipconfig /all
ping 192.168.50.10
```

The self-ping only proves the server's own TCP/IP stack works. Connectivity between machines was tested later from the client.

![Static IP verification](../screenshots/phase1/02-static-ip-verification.jpg)
*Hostname, static IP configuration and a successful self-ping.*

### 1.3 Active Directory Domain Services and DNS

I installed the **AD DS** role (Server Manager → Manage → Add Roles and Features). Installing the role only adds the software, so I then promoted the server to a domain controller:

| Wizard setting | Value |
|---|---|
| Deployment | Add a new forest, root domain `adlab.test` |
| Functional level | Windows Server 2016 |
| Options | DNS Server ✔, Global Catalog ✔, RODC ✘, DSRM password set |
| DNS delegation | Not created (expected warning, no parent zone) |
| NetBIOS name | `ADLAB` |

DNS was installed during promotion. Active Directory depends on it: clients use DNS to find the domain controller.

![AD DS role installed](../screenshots/phase1/03-adds-role-installed.jpg)
*AD DS role installed, ready to promote the server.*

```powershell
Get-Service NTDS,DNS
nslookup -type=SRV _ldap._tcp.dc._msdcs.adlab.test 192.168.50.10
nslookup lab-dc01.adlab.test 192.168.50.10
nltest /dsgetdc:adlab.test
```

Both services were running, the SRV lookup returned `lab-dc01.adlab.test` on port 389 (the record clients use to find a DC), the hostname resolved to `192.168.50.10`, and `nltest` found the DC. nslookup also printed "DNS request timed out" and "Server: UnKnown" before answering; "UnKnown" most likely means there is no reverse lookup (PTR) record for `192.168.50.10`. Neither affected the lab.

![AD DS and DNS verification](../screenshots/phase1/04-adds-dns-verification.jpg)
*AD DS and DNS services running, DNS lookup and domain controller discovery.*

### 1.4 DHCP

I installed the **DHCP Server** role and **authorized** it in Active Directory. A Windows DHCP server in a domain must be authorized before it hands out addresses, which stops someone from bringing up another Windows DHCP server with wrong settings.

```powershell
Get-Service DHCPServer
Get-DhcpServerInDC
```

![DHCP authorized](../screenshots/phase1/05-dhcp-authorized.jpg)
*DHCP Server service running and authorized in Active Directory.*

Then I created and activated the scope **ADLAB-Clients**: `192.168.50.100`–`192.168.50.150`, mask `255.255.255.0`, 8-day lease, option 006 DNS `192.168.50.10`, option 015 domain `adlab.test`, no router option.

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 192.168.50.0
Get-DhcpServerv4Binding
```

![DHCP scope and options](../screenshots/phase1/06-dhcp-scope-options.jpg)
*DHCP scope, options and interface binding verified.*

### 1.5 Windows client and domain join

I created **LAB-CLIENT01** with Windows 11 Enterprise Evaluation (Home edition can't join a domain), 4 GB RAM, 2 vCPU, a 70 GB dynamic disk, and EFI, TPM 2.0 and Secure Boot, which Windows 11 requires. After installation on NAT, I moved its adapter to `AD-LAB`, the same internal network as the server.

![Windows 11 installed](../screenshots/phase1/07-client-installed.jpg)
*Windows 11 Enterprise Evaluation installed on LAB-CLIENT01.*

```cmd
ipconfig /all
ping 192.168.50.10
nslookup lab-dc01.adlab.test 192.168.50.10
```

The client got `192.168.50.100`, DHCP and DNS server `192.168.50.10` and suffix `adlab.test` from my DHCP server, could ping the DC, and resolved its name through DNS.

![Client DHCP and DNS](../screenshots/phase1/08-client-dhcp-dns.jpg)
*LAB-CLIENT01 got its IP configuration from DHCP and resolved the DC through DNS.*

I joined the client to `adlab.test` (`sysdm.cpl` → Change → Domain) with the domain administrator account and restarted. Joining creates a computer account in Active Directory, so the DC can authenticate users on this machine and manage it with Group Policy.

![Domain join](../screenshots/phase1/09-domain-join.jpg)
*LAB-CLIENT01 joined to the adlab.test domain.*

Finding the domain and being a member of it aren't the same thing, so I verified both:

```powershell
nltest /dsgetdc:adlab.test
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
```

![DC discovery and membership](../screenshots/phase1/10-dc-discovery-membership.jpg)
*Domain controller discovery (nltest) and domain membership (PartOfDomain = True).*

### 1.6 Time synchronization

Kerberos requires the client and DC clocks to be within 5 minutes of each other.

```powershell
w32tm /query /source
w32tm /query /status
```

The DC uses its own clock (`Local CMOS Clock`), acceptable for an isolated lab, and the client syncs from `LAB-DC01.adlab.test`.

![Time sync](../screenshots/phase1/11-time-sync.jpg)
*The DC uses its local clock; the client syncs its time from LAB-DC01.*

Two time issues came up along the way:

1. **Both VMs days behind the real date** after being resumed from a saved state, because the DC's only time source is its own clock. Fix: set the correct time on the DC, then `w32tm /resync /rediscover` on the client.
2. **Client 16 hours behind the DC.** `w32tm /stripchart /computer:LAB-DC01.adlab.test /samples:3 /dataonly` showed an offset of about 0.001 s, so sync was fine. The cause was the client's time zone (US Pacific vs. UTC+8); time sync copies UTC, and each machine keeps its own time zone. Fix: `Set-TimeZone -Id "Singapore Standard Time"`.

### 1.7 Domain sign-in

I created a test user in Active Directory Users and Computers and signed in to LAB-CLIENT01 as `ADLAB\test-user1`.

```cmd
whoami
echo %LOGONSERVER%
```

`whoami` returned `adlab\test-user1` (a domain account) and `%LOGONSERVER%` returned `\\LAB-DC01`, the DC that authenticated the sign-in.

![Domain user sign-in](../screenshots/phase1/12-domain-user-signin.jpg)
*Signed in on LAB-CLIENT01 as a domain user, authenticated by LAB-DC01.*

**Phase 1 result:** the domain works end to end, from DHCP and DNS to joining the domain and signing in with a domain account.

---

## Phase 2 — Identity and access management

**Goal:** organize the domain like a small company and make sure each department can open only its own shared folder.

### 2.1 OUs, users and groups

In Active Directory Users and Computers I created the OUs `Employees` (with `HR` and `Sales` inside), `Groups` and `Workstations`, the users `hr.user1` (HR) and `sales.user1` (Sales), and the global security groups `GG-HR` and `GG-Sales`, with each user added to their department's group. I moved `LAB-CLIENT01` from the default `Computers` container into `Workstations`.

```powershell
Get-ADGroupMember -Identity "GG-HR" | Select-Object SamAccountName
Get-ADGroupMember -Identity "GG-Sales" | Select-Object SamAccountName
Get-ADUser -Filter * -SearchBase "OU=Employees,DC=adlab,DC=test" | Select-Object SamAccountName, DistinguishedName
Get-ADComputer LAB-CLIENT01 | Select-Object DistinguishedName
```

![OUs, users and groups](../screenshots/phase2/01-ous-users-groups.jpg)
*Group memberships, user OU locations and LAB-CLIENT01 in the Workstations OU.*

### 2.2 Department shared folders

I created `C:\Shares\HR` and `C:\Shares\Sales` and shared them as `\\LAB-DC01\HR` and `\\LAB-DC01\Sales`:

- **Share permissions:** removed `Everyone`; `Authenticated Users: Change`, `Administrators: Full Control`.
- **NTFS permissions:** disabled inheritance (converted inherited permissions to explicit), removed `Users`, granted only the department group **Modify** (`GG-HR` on HR, `GG-Sales` on Sales).

While verifying with `Get-SmbShareAccess`, I found the Sales share set to Read instead of Change (a missed checkbox) and corrected it.

```powershell
Get-SmbShareAccess -Name HR, Sales
(Get-Acl C:\Shares\HR).Access | Select-Object IdentityReference, FileSystemRights, IsInherited | Format-Table
(Get-Acl C:\Shares\Sales).Access | Select-Object IdentityReference, FileSystemRights, IsInherited | Format-Table
```

![NTFS permissions](../screenshots/phase2/02-ntfs-permissions.jpg)
*NTFS permissions on the HR and Sales folders.*

### 2.3 Access testing

Signed in as `hr.user1`, `whoami /groups` showed `GG-HR` in the user's sign-in token. Windows builds the token at sign-in, which is why a user added to a group must sign out and back in before the new access works.

![HR user token](../screenshots/phase2/03-hr-user-token.jpg)
*hr.user1 signed in, with GG-HR in the user's token.*

![HR share write](../screenshots/phase2/04-hr-share-write.jpg)
*hr.user1 created and saved a file in \\\\LAB-DC01\\HR.*

![HR denied Sales](../screenshots/phase2/05-hr-denied-sales.jpg)
*hr.user1 denied access to \\\\LAB-DC01\\Sales: the share layer lets any signed-in user through, but NTFS on Sales only allows GG-Sales.*

![Sales share write](../screenshots/phase2/06-sales-share-write.jpg)
*sales.user1 created and saved a file in \\\\LAB-DC01\\Sales.*

![Sales denied HR](../screenshots/phase2/07-sales-denied-hr.jpg)
*sales.user1 denied access to \\\\LAB-DC01\\HR.*

```powershell
Get-ChildItem C:\Shares\HR, C:\Shares\Sales
```

![Server-side check](../screenshots/phase2/08-server-side-check.jpg)
*Server-side check: each test file is in the correct department folder.*

| User | Own department share | Other department share |
|---|---|---|
| hr.user1 | HR: allowed (file created) | Sales: denied |
| sales.user1 | Sales: allowed (file created) | HR: denied |

---

## Phase 3 — Group Policy management

**Goal:** enforce company rules centrally with Group Policy Objects (GPOs).

### 3.1 Password and account lockout policy

```powershell
Get-ADDefaultDomainPasswordPolicy
```

The default policy had `LockoutThreshold 0`: accounts never lock out, however many wrong passwords someone tries.

![Policy before](../screenshots/phase3/01-password-policy-before.jpg)
*Before: the default domain password policy (lockout threshold 0).*

I edited the **Default Domain Policy** (Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies). For domain accounts, password and lockout policies only take effect from a GPO linked to the domain; linking them to an OU like HR would not work (that would need Fine-Grained Password Policies).

| Setting | Before | After |
|---|---|---|
| Minimum password length | 7 | 10 characters |
| Maximum password age | 42 days | 90 days |
| Minimum age / history / complexity | 1 day / 24 / Enabled | unchanged |
| Account lockout threshold | 0 (never) | 5 invalid attempts |
| Lockout duration / reset counter after | 30 / 30 minutes | 15 / 15 minutes |

```powershell
gpupdate /force
Get-ADDefaultDomainPasswordPolicy   # on LAB-DC01
net accounts /domain                # on LAB-CLIENT01
```

![Policy after](../screenshots/phase3/02-password-policy-after.jpg)
*After: the updated policy on LAB-DC01.*

![Policy on client](../screenshots/phase3/03-policy-client-view.jpg)
*The same policy seen from LAB-CLIENT01.*

**Lockout test:** five wrong passwords for `hr.user1`, then "The referenced account is currently locked out".

![Lockout](../screenshots/phase3/04-lockout-test.jpg)
*hr.user1 locked out after 5 wrong passwords.*

```powershell
Get-ADUser hr.user1 -Properties LockedOut, BadLogonCount, LockoutTime | Select-Object SamAccountName, LockedOut, BadLogonCount, LockoutTime
Search-ADAccount -LockedOut | Select-Object SamAccountName
Unlock-ADAccount -Identity hr.user1
```

The DC showed `LockedOut: True` and `BadLogonCount: 5`. After `Unlock-ADAccount`, `LockedOut` was `False` and `hr.user1` could sign in again.

![Unlocked](../screenshots/phase3/05-account-unlocked.jpg)
*Account unlocked with Unlock-ADAccount.*

### 3.2 Department drive mapping

I created **USR - Department Drive Maps** and linked it to the `Employees` OU. A mapped drive belongs to the user, so it uses User Configuration and is linked where the user accounts are.

![Drive map GPO link](../screenshots/phase3/06-drive-map-gpo-link.jpg)
*USR - Department Drive Maps linked to the Employees OU.*

Under User Configuration → Preferences → Windows Settings → Drive Maps:

| Drive | Location | Label | Action | Item-level targeting |
|---|---|---|---|---|
| H: | `\\LAB-DC01\HR` | HR Share | Update, Reconnect | Security group `GG-HR` (user in group) |
| S: | `\\LAB-DC01\Sales` | Sales Share | Update, Reconnect | Security group `GG-Sales` (user in group) |

Targeting only decides who **sees** the drive letter; access to the files is still controlled by NTFS.

![Drive maps](../screenshots/phase3/07-drive-maps.jpg)
*The two drive maps in the GPO.*

```cmd
net use
gpresult /r /scope user
```

![HR drive](../screenshots/phase3/08-hr-drive-h.jpg)
*hr.user1 gets HR Share (H:) and no Sales drive.*

![gpresult HR](../screenshots/phase3/09-gpresult-hr.jpg)
*gpresult: the drive map GPO applied to hr.user1, with GG-HR in the user's groups.*

![Sales drive](../screenshots/phase3/10-sales-drive-s.jpg)
*sales.user1 gets Sales Share (S:) and no HR drive.*

![gpresult Sales](../screenshots/phase3/11-gpresult-sales.jpg)
*gpresult: the drive map GPO applied to sales.user1, with GG-Sales in the user's groups.*

### 3.3 USB storage restriction

I created **CMP - Block USB Storage**, a Computer Configuration GPO linked to the `Workstations` OU, so it applies to LAB-CLIENT01 whoever signs in. The DC sits in the Domain Controllers OU and isn't affected.

![USB GPO link](../screenshots/phase3/12-usb-gpo-link.jpg)
*CMP - Block USB Storage linked to the Workstations OU.*

Administrative Templates → System → Removable Storage Access: **Removable Disks: Deny read access** and **Removable Disks: Deny write access** enabled. The policy blocks USB storage; keyboards and mice still work.

![USB settings](../screenshots/phase3/13-usb-settings.jpg)
*Removable Disks: Deny read and Deny write access enabled.*

Computer policies apply at startup, so after `gpupdate /force` I restarted the client, then checked from an Administrator prompt:

```cmd
gpresult /r /scope computer
```
```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}"
```

![gpresult computer](../screenshots/phase3/14-gpresult-computer.jpg)
*Computer settings: CMP - Block USB Storage and Default Domain Policy applied.*

![USB registry](../screenshots/phase3/15-usb-registry.jpg)
*Registry check: Deny_Read and Deny_Write are both 1 on LAB-CLIENT01.*

The registry values prove the block is in effect on the machine, not just configured on the DC. It wasn't tested with a physical USB drive in the VM.
