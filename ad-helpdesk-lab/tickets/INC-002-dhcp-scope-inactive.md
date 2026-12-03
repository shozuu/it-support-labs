# INC-002 — "Nothing on the network works"

| Field | Value |
|---|---|
| Ticket ID | INC-002 |
| Type | Incident |
| Opened / closed | 12/02/2026 / 12/02/2026 |
| Requester | hr.user1 (HR) |
| Priority | High: the user can't work, and all network resources are affected |
| Status | Resolved |

> **Lab setup:** a script on LAB-DC01 introduced one of three network-level faults at random (wrong DNS server handed out by DHCP, DNS Server service stopped, or DHCP scope deactivated). The client then ran `ipconfig /release` and `ipconfig /renew` and restarted, to simulate picking up fresh settings on a Monday morning.

## Reported issue

> "I came in this morning and signed in, but my H: drive is gone and I can't open anything on the network. Everything was fine on Friday."

## Investigation

**Reproduce.** Sign-in still worked, but H: showed "This connection has not been restored". Unlike a permissions problem, the server never answered at all, which pointed to the network.

![H: disconnected](../screenshots/tickets/INC-002/01-h-drive-disconnected.jpg)
*The H: drive can't reconnect.*

**First theory:** LAB-CLIENT01 and LAB-DC01 were no longer on the same network.

**Scope.** The same happened for hr.user1, sales.user1 and maria.santos, so it wasn't account-specific: it was the computer or the network.

**Bottom-up checks on the client:**

| Check | Result | Meaning |
|---|---|---|
| `ipconfig /all` | IPv4 **169.254.58.245**, mask 255.255.0.0, no DHCP server, no gateway, only placeholder DNS servers (`fec0:0:0:ffff::1–3`) | **APIPA**: Windows assigns itself a 169.254.x.x address when it asks for DHCP and nobody answers |
| `ping 192.168.50.10` | "Transmit failed. General failure" | No route from 169.254.0.0/16 to 192.168.50.0/24, so the packet can't even be sent |
| `ping LAB-DC01` | **Replies** from LAB-DC01.local over IPv6 link-local (`fe80::…`) | The VMs can still reach each other, which **disproves the first theory**. The name was found through local multicast resolution, not DNS |
| `nslookup lab-dc01.adlab.test` | No response from server | No real DNS server configured |
| `nltest /dsgetdc:adlab.test` | ERROR_NO_SUCH_DOMAIN | Without DNS, the client can't find the domain controller |

![APIPA](../screenshots/tickets/INC-002/02-apipa.jpg)
*ipconfig /all: APIPA address, no DHCP server, no real DNS server.*

![General failure](../screenshots/tickets/INC-002/03-ping-general-failure.jpg)
*ping 192.168.50.10: "General failure", no route from the APIPA network.*

![IPv6 ping, DNS fails](../screenshots/tickets/INC-002/04-ipv6-ping-dns-fail.jpg)
*ping LAB-DC01 answers over IPv6 link-local, but DNS and DC discovery fail.*

Everything pointed to the client not getting IPv4 settings from DHCP.

**Confirm on the DC.** In the DHCP console, the scope **ADLAB-Clients** had a red down arrow (deactivated), while the DHCP Server service itself was running.

```powershell
Get-DhcpServerv4Scope                                 # State: InActive
Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.50.0  # 0 free, 0 in use
```

![Scope inactive](../screenshots/tickets/INC-002/05-scope-inactive.jpg)
*Get-DhcpServerv4Scope shows the ADLAB-Clients scope as InActive.*

## Root cause

The DHCP scope **ADLAB-Clients** (192.168.50.0/24) was deactivated. When the client renewed its lease, nobody answered, so it gave itself an APIPA address and lost its DNS server. Without DNS it couldn't find the domain controller or reach `\\LAB-DC01\HR`. Users could still sign in because Windows caches the credentials of previous domain sign-ins.

## Resolution

Activated the scope in the DHCP console (right-click the scope → **Activate**).

![Activate scope](../screenshots/tickets/INC-002/06-activate-scope.jpg)
*Activating the ADLAB-Clients scope.*

## Verification

- DC: `Get-DhcpServerv4Scope` shows **Active**, and the statistics show free addresses again.
- Client, after a restart: `192.168.50.100` with DHCP and DNS server `192.168.50.10`, and `ping 192.168.50.10` succeeds.
- As the user: H: reconnects and a new file can be created.

![Client restored](../screenshots/tickets/INC-002/07-client-restored.jpg)
*Client back on 192.168.50.100 with DHCP and DNS from LAB-DC01.*

![H: works](../screenshots/tickets/INC-002/08-h-drive-works.jpg)
*H: works again after the fix.*

## Prevention / notes

- Monitor the scope state and free addresses, so an inactive or full scope raises an alert before users notice.
- Restrict and log changes to DHCP. For redundancy, configure DHCP failover with a second server.
- A **169.254.x.x** address points straight at DHCP. Checking from the bottom up (IP config → ping by IP → name resolution → DC discovery) found it quickly.
- "General failure" means the packet couldn't be sent (no route); "Request timed out" means it was sent but nothing answered.
- Cached credentials let users sign in during an outage, which can hide a network problem at first.
