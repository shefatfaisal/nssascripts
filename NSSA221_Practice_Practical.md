# NSSA-221 — Practice Practical Walkthrough

**Practice date:** December 15, 2026  
**Domain:** `jensenhuang.com`  
**Goal:** Build a four-VM network, configure routing, AD DS, DHCP and DNS, join Windows 11 to the domain, and verify authentication and connectivity.

Based on the supplied Practice Practical and today's walkthrough. Commands are alternatives to GUI steps where indicated; do not repeat a completed configuration unnecessarily. Confirm whether scripts are allowed in the actual exam.

## 1. Network configuration reference

| VM | Hostname | IPv4 address | Role |
|---|---|---|---|
| pfSense | cuda | 192.168.82.254/24 | Router |
| Windows Server 2025 | hopper | 192.168.82.1/24 | AD DS, DNS, DHCP |
| Windows 11 | geforce | DHCP (192.168.82.12 observed during practice) | Domain client |
| Rocky Linux | blackwell | DHCP (check actual lease) | Linux client |

| Setting | Value |
|---|---|
| Network | 192.168.82.0/24 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.82.254 |
| DNS server | 192.168.82.1 |
| DNS suffix | jensenhuang.com |
| DHCP range | 192.168.82.11–192.168.82.200 |
| Lease duration | 8 hours |
| Reverse lookup zone | 82.168.192.in-addr.arpa |

```text
                 Lab NAT / Internet
                         |
                    WAN (DHCP)
                    pfSense cuda
                  LAN 192.168.82.254
                         |
                VMware LAN segment
             +-----------+-----------+
             |           |           |
           hopper      geforce     blackwell
         .82.1/24       DHCP         DHCP
         AD/DNS/DHCP    Win11        Rocky
```

## 2. Prepare BENCH and create linked clones

1. Reboot BENCH and clean previous files on `T:\` using the course procedure. Do not delete required base VMs.
2. Start a timer; record the time for each stage.
3. In VMware Workstation, select each base VM and use **VM > Manage > Clone**. Select the appropriate base state/snapshot and **Create a linked clone**.
4. Name the clones `cuda`, `hopper`, `geforce`, and `blackwell`. Store all four on Thawspace (`T:\`).
5. Set the network adapters under **VM > Settings > Network Adapter**:

| VM / interface | Connection |
|---|---|
| pfSense WAN | Lab NAT network |
| pfSense LAN | LAN segment |
| hopper | Same LAN segment |
| geforce | Same LAN segment |
| blackwell | Same LAN segment |

Check Connected and Connect at power on. All LAN interfaces must use the exact same segment. The VMware clone name does not automatically change the guest OS hostname.

## 3. Configure pfSense (cuda)

1. Open the console and select `2) Set interface(s) IP address`.
2. Set WAN IPv4 to DHCP on the lab NAT network.
3. Set LAN IPv4 to `192.168.82.254`, prefix `24`.
4. Leave LAN upstream gateway blank (none).
5. Disable the pfSense DHCP server on LAN. Windows Server will provide DHCP.
6. When asked whether to revert the webConfigurator to HTTP, answer `n` to retain HTTPS.
7. When accessible from the LAN, open `https://192.168.82.254`, then **System > General Setup** and set hostname `cuda`, domain `jensenhuang.com`. Verify the address before accepting a lab self-signed certificate warning.

Verify WAN has a DHCP address and LAN shows `192.168.82.254/24`. The interface names can vary. The web interface hostname/domain setting was covered today but not separately verified in chat.

## 4. Configure Windows Server (hopper)

### Rename the server

1. Run `sysdm.cpl` (Win+R).
2. Computer Name > Change > enter `hopper`.
3. Restart.

### Configure the static address

Run `ncpa.cpl` > Ethernet > Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties.

- IP: `192.168.82.1`
- Mask: `255.255.255.0`
- Gateway: `192.168.82.254`
- Preferred DNS: `192.168.82.1`
- Alternate DNS: blank

Verify:

```powershell
hostname
ipconfig /all
ping 192.168.82.254
ping 8.8.8.8
```

An external ping may fail if the lab network blocks ICMP or internet access. DNS may not work until the DNS role is configured.

## 5. Install AD DS, DNS and DHCP

### GUI method

Server Manager > Manage > Add Roles and Features > Role-based or feature-based installation > select hopper. Select:

- Active Directory Domain Services
- DNS Server
- DHCP Server

Accept Add Features prompts, then install.

### PowerShell alternative

Run as Administrator:

```powershell
Install-WindowsFeature AD-Domain-Services,DNS,DHCP -IncludeManagementTools
```

### Promote the server

1. Server Manager notification flag > Promote this server to a domain controller.
2. Add a new forest: `jensenhuang.com`.
3. Keep the selected functional levels (Windows Server 2025 in today's generated script), DNS Server and Global Catalog enabled; leave RODC unchecked.
4. Set a DSRM password. Do not store real passwords in this guide.
5. DNS delegation: no delegation needed for this standalone lab forest.
6. NetBIOS name: `JENSENHUANG`.
7. Keep default database, log and SYSVOL paths.
8. Complete prerequisite checks and install; server restarts.

The View Script button shows the equivalent deployment script. Today's generated script was:

```powershell
Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\WINDOWS\NTDS" `
-DomainMode "Win2025" `
-DomainName "jensenhuang.com" `
-DomainNetbiosName "JENSENHUANG" `
-ForestMode "Win2025" `
-InstallDns:$true `
-LogPath "C:\WINDOWS\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\WINDOWS\SYSVOL" `
-Force:$true
```

This promotes the server and installs/configures DNS as needed; it does not configure DHCP. Use it instead of the promotion wizard, not after successful promotion. It requires the AD DS role and prompts for the DSRM password if omitted.

After restart, sign in as `JENSENHUANG\Administrator`. Run `dsa.msc` and verify the domain exists.

### Troubleshooting: DNS and DHCP not visible after restart

This happened today; the roles subsequently appeared. Refresh Server Manager (F5) and check:

```powershell
Get-WindowsFeature AD-Domain-Services,DNS,DHCP
Get-Service DNS,DHCPServer,NTDS
```

If roles really are missing:

```powershell
Install-WindowsFeature DNS,DHCP -IncludeManagementTools
```

Do not promote the domain controller again simply because the dashboard is slow to refresh.

## 6. Configure Windows DHCP

1. Server Manager > Tools > DHCP (`dhcpmgmt.msc`).
2. Complete DHCP post-install configuration if prompted. Right-click the server > Authorize > Refresh. If already authorized, proceed.
3. IPv4 > New Scope.
4. Name: `Lab LAN`; range `192.168.82.11` to `192.168.82.200`; mask `255.255.255.0`; no exclusions needed for this range.
5. Set lease duration to **0 days, 8 hours, 0 minutes**.
6. Configure options now:
   - 003 Router: `192.168.82.254` (click Add).
   - 006 DNS Servers: `192.168.82.1` (remove unrelated DNS servers).
   - 015 DNS Domain Name: `jensenhuang.com`.
   - Skip WINS.
7. Activate the scope.

### PowerShell alternative (after domain promotion)

```powershell
Add-DhcpServerInDC -DnsName "hopper.jensenhuang.com" -IPAddress 192.168.82.1
Add-DhcpServerv4Scope -Name "Lab LAN" -StartRange 192.168.82.11 -EndRange 192.168.82.200 -SubnetMask 255.255.255.0 -LeaseDuration 08:00:00 -State Active
Set-DhcpServerv4OptionValue -ScopeId 192.168.82.0 -Router 192.168.82.254 -DnsServer 192.168.82.1 -DnsDomain "jensenhuang.com"
```

Check Scope Options and Address Leases. Do not create duplicate scopes.

## 7. Configure Windows 11 (geforce)

1. Sign in with the local administrator (`student`).
2. Run `sysdm.cpl` > Computer Name > Change > `geforce`. Keep WORKGROUP for now and restart.
3. Run `ncpa.cpl` > Ethernet Properties > IPv4 Properties.
4. Select Obtain an IP address automatically and Obtain DNS server address automatically.
5. Renew and verify:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
ping 192.168.82.254
ping 192.168.82.1
ping hopper.jensenhuang.com
```

Check DHCP Enabled = Yes, IP within scope, DNS and DHCP server `192.168.82.1`, gateway `192.168.82.254`, DNS suffix `jensenhuang.com`. Verify the lease in DHCP Manager.

### Troubleshooting encountered today: missing default gateway

Windows 11 received `192.168.82.12` but the gateway was blank. Local ping still worked because devices on the same subnet communicate directly; a default gateway is needed for normal communication outside the subnet.

Fix on hopper: DHCP > IPv4 > Scope > Scope Options > Configure Options > check **003 Router**, enter `192.168.82.254`, click Add, Apply, OK. Renew the client lease. Do not manually assign a gateway to the DHCP client.

The screenshot also showed a lease lasting 8 days rather than 8 hours. Correct the scope properties to 0 days, 8 hours, 0 minutes and renew. The practical explicitly requires both settings.

## 8. Configure Rocky Linux (blackwell)

```bash
sudo hostnamectl set-hostname blackwell.jensenhuang.com
hostname
hostname -f
nmcli connection show
```

Identify the actual connection profile name (not necessarily the interface name). The example below assumes `ens33`. Replace it if different. If already using DHCP with no manual overrides, no change is necessary.

```bash
sudo nmcli con mod ens33 ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns "" ipv4.ignore-auto-dns no
sudo nmcli con down ens33
sudo nmcli con up ens33
```

| Setting | Meaning |
|---|---|
| ipv4.method auto | Use DHCP |
| ipv4.addresses "" | Clear manually configured IPv4 addresses |
| ipv4.gateway "" | Clear manual gateway |
| ipv4.dns "" | Clear manual DNS servers |
| ipv4.ignore-auto-dns no | Accept DNS settings from DHCP |

Verify:

```bash
ip -4 addr
ip route
cat /etc/resolv.conf
ping -c 4 192.168.82.254
ping -c 4 192.168.82.1
ping -c 4 hopper.jensenhuang.com
```

Check both clients in DHCP Address Leases. Rocky does not need to join Active Directory for this practical.

## 9. Configure DNS records

### Why DNS records are necessary

DHCP assigns addresses; DNS maps names to addresses (A records) and addresses to names (PTR records). A DHCP lease alone does not guarantee a DNS record. A manually created record can become stale if the IP changes. Clients usually renew existing leases rather than changing address every renewal. Dynamic DNS can automate updates when correctly configured; reservations can keep an address consistent. Neither is required by this practical.

### Create the reverse lookup zone first

1. Run `dnsmgmt.msc` on hopper.
2. Reverse Lookup Zones > New Zone.
3. Primary zone; store in Active Directory.
4. Replicate to DNS servers on domain controllers in this domain.
5. IPv4 Reverse Lookup Zone.
6. Network ID: `192.168.82` (not the server address).
7. Allow only secure dynamic updates > Finish.

Expected zone: `82.168.192.in-addr.arpa`.

### Create or correct A and PTR records

Forward Lookup Zones > `jensenhuang.com` > New Host (A or AAAA). Enter the short name and actual IPv4 address; check Create associated pointer (PTR) record and click Add Host.

| Name | Address |
|---|---|
| cuda | 192.168.82.254 |
| hopper | 192.168.82.1 |
| geforce | Current lease (192.168.82.12 observed) |
| blackwell | Current lease (not recorded in chat) |

Do not duplicate existing A records. Hopper's A record normally already exists from domain promotion. For any missing PTR, right-click the reverse zone > New Pointer (PTR), enter the IP and FQDN (e.g. `hopper.jensenhuang.com`). Verify all four current A and PTR mappings; correct stale records.

```powershell
nslookup cuda.jensenhuang.com
nslookup hopper.jensenhuang.com
nslookup geforce.jensenhuang.com
nslookup blackwell.jensenhuang.com
nslookup 192.168.82.254
nslookup 192.168.82.1
nslookup 192.168.82.12
# Also query Blackwell's actual IPv4 address.
Resolve-DnsName jensenhuang.com
Resolve-DnsName hopper.jensenhuang.com -Server 192.168.82.1
Resolve-DnsName 192.168.82.1
```

Use Geforce's current address if it has changed. For domain discovery, a stronger additional test is:

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.jensenhuang.com
```

A reverse lookup should return the matching FQDN. A successful hostname lookup is not the same as successful ping: firewall rules may block ICMP.

## 10. Create Active Directory users

Run `dsa.msc` > jensenhuang.com > Users > New > User.

| Field | Standard account | Administrator account |
|---|---|---|
| First name | GPU | GPU |
| Last name | User | Admin |
| User logon name | gpu.user | gpu.admin |
| Group membership | Domain Users | Domain Users, Domain Admins |

Set lab passwords. For practice convenience, uncheck User must change password at next logon if appropriate. Do not use lab password practices in production.

For `gpu.admin`: Properties > Member Of > Add > Domain Admins > Check Names > OK > Apply. Leave `gpu.user` as a standard domain user.

```powershell
Get-ADPrincipalGroupMembership gpu.user | Select-Object Name
Get-ADPrincipalGroupMembership gpu.admin | Select-Object Name
```

A local administrator manages its individual computer; a domain administrator has domain-wide administrative authority by default. The username itself does not grant privileges. RSAT can manage AD, DNS and DHCP remotely from a supported Windows 11 edition if installed and permitted; it is not required here.

## 11. Join Windows 11 to the domain

**Join first, restart, then sign in using a domain account.**

1. On Geforce, sign in as the local administrator (`.\student`).
2. Check DNS with `nslookup jensenhuang.com`; verify the DNS server is `192.168.82.1`.
3. Run `sysdm.cpl` > Computer Name > Change.
4. Under Member of, select Domain and enter `jensenhuang.com`.
5. When prompted, enter `gpu.admin@jensenhuang.com` and its password.
6. Confirm Welcome to the jensenhuang.com domain and restart.
7. Select Other user and sign in as `gpu.admin@jensenhuang.com`.

```cmd
whoami /upn
```

Expected: `gpu.admin@jensenhuang.com`.

8. Sign out and sign in as `gpu.user@jensenhuang.com`. Repeat `whoami /upn`.

Expected: `gpu.user@jensenhuang.com`.

9. On hopper, run `dsa.msc` > jensenhuang.com > Computers and verify the `GEFORCE` computer account.

## 12. Final verification

On Windows 11, signed in as the standard user:

```cmd
whoami /upn
ipconfig /all
ping hopper.jensenhuang.com
nslookup 192.168.82.1
```

On Rocky Linux:

```bash
ping -c 4 hopper.jensenhuang.com
```

On Windows Server:

```powershell
ping geforce.jensenhuang.com
ping blackwell.jensenhuang.com
```

Confirm replies come from the correct addresses. If ping fails but DNS works, check the target's firewall and enable the appropriate inbound ICMP Echo Request rule for the lab network profile if needed, rather than disabling the entire firewall.

## 13. Final exam checklist

- [ ] BENCH prepared and timer started.
- [ ] Four linked clones stored on T: and powered on.
- [ ] pfSense WAN DHCP, LAN static, LAN DHCP disabled.
- [ ] All guest LAN connections share the same LAN segment.
- [ ] All four hostnames and DNS suffixes configured.
- [ ] Hopper static IP, gateway and DNS correct.
- [ ] AD DS, DNS, DHCP roles installed; new forest created.
- [ ] DHCP authorized, scope active, correct range and 8-hour lease.
- [ ] DHCP options 003, 006 and 015 correct.
- [ ] Both clients have correct DHCP leases.
- [ ] Four correct A records and four matching PTR records.
- [ ] gpu.user is a standard user; gpu.admin is in Domain Admins.
- [ ] Geforce domain joined and computer account verified.
- [ ] Both domain accounts logged in; whoami /upn verified.
- [ ] All required ping tests pass.
- [ ] Reverse lookup of 192.168.82.1 returns hopper.jensenhuang.com.
- [ ] Record elapsed time and which task to practice again.
- [ ] If saving work, shut down VMs and copy using the course procedure (linked clones depend on their base disks).

## Practice outcome and lessons

All six practical sections were reported completed today. Conversation timestamps suggest approximately 1 hour 50 minutes, not a measured exam time. Individual stage times and Blackwell's exact lease were not recorded. No independent inspection of the final VM state was performed.

Focus on DHCP scope options (especially clicking Add for the gateway), lease duration units, DNS reverse zones, and the order of domain joining versus domain user login. Practice running through the checklist independently next time.
