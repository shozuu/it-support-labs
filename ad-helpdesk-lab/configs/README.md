# Configuration exports

Settings exported from LAB-DC01 with PowerShell, as evidence of the actual configuration. They contain lab data only (domain `adlab.test`, test accounts) and no passwords.

| File | Contents | Exported with |
|---|---|---|
| `gpo-report.html` | Every GPO: settings, links, security filtering | `Get-GPOReport -All -ReportType Html` |
| `ad-ous.csv` | Organizational units | `Get-ADOrganizationalUnit` |
| `ad-users.csv` | Users, department, title, OU and group membership | `Get-ADUser` |
| `ad-groups.csv` | Security groups and their members | `Get-ADGroup`, `Get-ADGroupMember` |
| `dhcp-config.xml` | Full DHCP server configuration (scope, options) | `Export-DhcpServer` |
| `dns-records.csv` | Records in the `adlab.test` zone | `Get-DnsServerResourceRecord` |
| `share-permissions.csv` | Share permissions on HR and Sales | `Get-SmbShareAccess` |
| `ntfs-permissions.txt` | NTFS permissions on `C:\Shares\HR` and `C:\Shares\Sales` | `icacls` |
| `password-policy.txt` | Domain password and lockout policy | `Get-ADDefaultDomainPasswordPolicy` |
