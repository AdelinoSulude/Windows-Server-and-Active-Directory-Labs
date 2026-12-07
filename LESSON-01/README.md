# LESSON 01 — Join Two Windows 11 Pro Clients to an Active Directory Domain

## 1. Objective

Join two Windows 11 Pro client machines to a Windows Server 2022 Active Directory domain (`corp.lab`).

This exercise demonstrates domain integration, DNS configuration, network connectivity, centralized authentication, and computer account management.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Repository | `Windows-Server-and-Active-Directory-Labs` |
| Server OS | Windows Server 2022 |
| Server hostname | `WinSer2022-DC01` |
| Server IP address | `10.0.0.22` |
| Server role | Domain Controller |
| Domain name | `corp.lab` |
| DNS server | `10.0.0.22` |
| Client 01 OS | Windows 11 Pro |
| Client 01 hostname | `DESKTOP-WIN10-1` |
| Client 01 IP address | `10.0.0.10` |
| Client 02 OS | Windows 11 Pro |
| Client 02 hostname | `DESKTOP-WIN10-2` |
| Client 02 IP address | `10.0.0.20` |
| Virtualization | Oracle VirtualBox |
| Network | VirtualBox NAT Network |

> **Note:** The client hostnames contain `WIN10`, but both machines are running Windows 11 Pro. The existing hostnames are retained for this lab.

## 3. Network Topology

```text
                  ACTIVE DIRECTORY DOMAIN
                          corp.lab
                             |
                    WinSer2022-DC01
                    Windows Server 2022
                       10.0.0.22
                       AD DS + DNS
                             |
                  VirtualBox NAT Network
                       10.0.0.0/24
                        /         \
                       /           \
          DESKTOP-WIN10-1       DESKTOP-WIN10-2
             10.0.0.10              10.0.0.20
           Windows 11 Pro         Windows 11 Pro
              Client 01              Client 02
```

*The `/24` subnet shown above must match the actual subnet mask configured in the lab.*

## 4. Prerequisites

- [ ] Windows Server 2022 installed.
- [ ] Server hostname configured as `WinSer2022-DC01`.
- [ ] Active Directory Domain Services (AD DS) installed and configured.
- [ ] Domain `corp.lab` created and operational.
- [ ] DNS Server operational and hosting the AD-integrated DNS zone.
- [ ] Domain Controller configured with static IP address `10.0.0.22`.
- [ ] Both Windows 11 Pro clients connected to the same VirtualBox network.
- [ ] Client 01 configured with IP address `10.0.0.10`.
- [ ] Client 02 configured with IP address `10.0.0.20`.
- [ ] Both clients configured to use `10.0.0.22` as their DNS server.
- [ ] Domain credentials with permission to join computers available.

## 5. Task Execution

### Step 1 — Verify Client Network Configuration

On each Windows 11 client, open PowerShell or Command Prompt and run:

```powershell
ipconfig /all
```

Verify the following:

| Setting | Client 01 | Client 02 |
|---|---|---|
| Hostname | `DESKTOP-WIN10-1` | `DESKTOP-WIN10-2` |
| IPv4 address | `10.0.0.10` | `10.0.0.20` |
| DNS server | `10.0.0.22` | `10.0.0.22` |
| DNS suffix/domain | `corp.lab` after domain join | `corp.lab` after domain join |

**Important:** Before joining the domain, configure each client to use the Domain Controller (`10.0.0.22`) as its DNS server. Do not use a public DNS server directly on the domain clients for Active Directory name resolution.

### Step 2 — Test Network Connectivity

Run the following command from both clients:

```powershell
ping 10.0.0.22
```

Expected result: the client can reach the Domain Controller.

If ping fails, investigate the IP configuration, subnet mask, VirtualBox network attachment, and firewall rules. A failed ping alone does not prove that all domain services are unavailable, because ICMP may be blocked.

### Step 3 — Verify DNS Resolution

Run these commands on both clients:

```powershell
nslookup corp.lab
```

```powershell
nslookup WinSer2022-DC01.corp.lab
```

Check the LDAP service record used to locate a Domain Controller:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.lab
```

Expected result: DNS returns the appropriate records for the `corp.lab` domain and its Domain Controller.

### Step 4 — Verify Domain Controller Discovery

Run:

```powershell
nltest /dsgetdc:corp.lab
```

Expected result: the client discovers `WinSer2022-DC01` as a Domain Controller for `corp.lab`.

### Step 5 — Join Client 01 to the Domain
### 3. Client 1
![Client 01 Domain Join](screenshots/04-client01-domain-join.png)
Machine: `DESKTOP-WIN10-1`

1. Sign in using a local administrator account.
2. Open **Settings**.
3. Navigate to **System → About**.
4. Open **Domain or workgroup** (or the advanced system settings option).
5. Select **Change** under Computer Name.
6. Select **Domain**.
7. Enter the domain name:

   ```text
   corp.lab
   ```

8. Enter credentials for an account authorized to join computers to the domain.
9. Confirm the successful domain-join message.
10. Restart the computer.

### Step 6 — Join Client 02 to the Domain
![Client 02 Domain Join](screenshots/05-client02-domain-join.png)
Machine: `DESKTOP-WIN10-2`

Repeat Step 5 using the same domain:

```text
corp.lab
```

Restart the computer after the successful domain-join confirmation.

### Alternative — Join the Domain Using PowerShell

On each client, open PowerShell as Administrator and run:

```powershell
Add-Computer -DomainName "corp.lab" -Credential (Get-Credential) -Restart
```

Enter credentials for an account authorized to join computers to the domain. Run the command separately on each client.

### Step 7 — Verify Domain Membership

After restarting, sign in using a domain account. For example:

```text
CORP\username
```

Run:

```powershell
whoami
```

Then verify the computer's domain membership:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

Expected results:

| Machine | Domain | PartOfDomain |
|---|---|---|
| `DESKTOP-WIN10-1` | `corp.lab` | `True` |
| `DESKTOP-WIN10-2` | `corp.lab` | `True` |

### Step 8 — Verify Computer Accounts on the Domain Controller

On `WinSer2022-DC01`:

1. Open **Server Manager**.
2. Select **Tools → Active Directory Users and Computers**.
3. Expand `corp.lab`.
4. Open the **Computers** container, unless the computer accounts were directed to another OU.
5. Confirm that both computer accounts are present.

Expected computer accounts:
![Active Directory Domain Join](screenshots/06-active-directory-computers.png)
```text
corp.lab
└── Computers
    ├── DESKTOP-WIN10-1
    └── DESKTOP-WIN10-2
```

## 6. Troubleshooting

| Problem | Possible cause | Troubleshooting |
|---|---|---|
| Domain not found | Incorrect DNS configuration | Set client DNS to `10.0.0.22` |
| Domain Controller unavailable | Network or service issue | Check IP configuration, connectivity, AD DS and DNS |
| Access denied | Invalid credentials or insufficient permissions | Verify the account and its domain-join permissions |
| DNS lookup failure | DNS service, zone, or record issue | Check DNS Server and AD DNS records |
| Domain join fails | Incorrect domain name or client configuration | Confirm `corp.lab` and validate DNS |
| Time synchronization error | Client/server clock difference | Check system time and domain time synchronization |

## 7. Evidence and Screenshots

Capture screenshots as you complete the practical work:

1. Domain Controller network configuration.
2. Client 01 IP and DNS configuration.
3. Client 02 IP and DNS configuration.
4. Successful domain-join confirmation on Client 01.
5. Successful domain-join confirmation on Client 02.
6. PowerShell output showing domain membership on both clients.
7. Active Directory Users and Computers showing both computer accounts.

### Screenshot Directory

```text
LESSON-01/
├── README.md
└── screenshots/
    ├── 01-domain-controller.png
    ├── 02-client01-ipconfig.png
    ├── 03-client02-ipconfig.png
    ├── 04-client01-domain-join.png
    ├── 05-client02-domain-join.png
    └── 06-active-directory-computers.png
```

## 8. Learning Outcomes

After completing this lesson, I should be able to:

- Configure Windows 11 Pro clients for Active Directory integration.
- Explain the relationship between AD DS and DNS.
- Test network connectivity between clients and a Domain Controller.
- Perform domain joins using the graphical interface and PowerShell.
- Verify domain membership and domain authentication.
- Identify and troubleshoot common domain-join problems.
- Verify computer accounts using Active Directory Users and Computers.

## 9. Completion Criteria

This lesson is complete when:

- [ ] Both Windows 11 Pro clients successfully join `corp.lab`.
- [ ] Both clients can authenticate using domain accounts.
- [ ] Both computer accounts are visible in Active Directory.
- [ ] Network and DNS checks have been completed.
- [ ] Practical screenshots have been added to the repository.

**Status:** Pending Practical Execution

**Technology Stack:** Windows Server 2022 | Windows 11 Pro | Active Directory Domain Services | DNS | PowerShell | Oracle VirtualBox
