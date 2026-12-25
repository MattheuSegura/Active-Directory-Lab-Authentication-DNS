# Active-Directory-Lab-Authentication & DNS

A hands-on lab that traces how a domain sign-in works, one layer at a time: DNS finding the domain controller, Kerberos proving who the user is, clocks staying in agreement, and the computer's own trust relationship with the domain. It builds on the domain from my [first Active Directory lab](https://github.com/MattheuSegura/active-directory-lab-vmware) and my [second lab on directories and identities](https://github.com/MattheuSegura/Active-Directory-Lab-Directories-Identities).

---

## 1. Summary

I used my existing `lab.local` domain to follow a sign-in from the bottom up. A computer first has to ask DNS which server handles sign-ins for the domain. Kerberos then issues tickets that prove who the user is. Those tickets only work if the clocks agree, and the whole exchange depends on the computer itself being trusted by the domain.

I checked each layer with read-only commands and matched every result against a second source: the records in DNS Manager, the tickets in a real user's own session, and the time source on the domain controller. The only change I made to the domain was one disposable test account, `Riley Morgan`.

Each check answers one specific question, and I kept the evidence for what it proves and what it does not. For example, a successful ping proves a server is reachable but says nothing about authentication, and a ticket proves a request succeeded but not that the user can open every folder.

## 2. Lab Environment

This lab reuses the environment from the first two labs. Nothing on the network changed.

| Component | Details |
|---|---|
| **Host OS** | Windows 11 Pro |
| **Hypervisor** | VMware Workstation Pro |
| **DC01** | Windows Server 2025 Standard Evaluation, 8 GB RAM, 2 vCPU. Roles: AD DS, DNS, Global Catalog. Static IP: `192.168.161.128` / `255.255.255.0` |
| **CLIENT01** | Windows Server 2025 Standard Evaluation, 8 GB RAM, 2 vCPU. Already domain-joined, and used here as the member computer and sign-in test machine. Static IP: `192.168.161.129` / `255.255.255.0`. DNS: `192.168.161.128` (DC01) |
| **Lab network** | Both VMs on a VMware NAT network |
| **Domain** | `lab.local` (NetBIOS: `LAB`) |
| **New in this lab** | An `Authentication Lab` OU directly under the domain, holding one standard test user, `Riley Morgan` (`riley.morgan`) |

## 3. Build Walkthrough

### 3.1 Check which DNS server the computer uses
On `CLIENT01`, in an administrator PowerShell window, confirmed the machine, the account running the commands, the domain trust and the DNS client setting:

```powershell
Test-ComputerSecureChannel -Verbose
whoami
ping dc01
Get-DnsClientServerAddress -AddressFamily IPv4
```

| Check | Result |
|---|---|
| Secure channel | `True`: the channel between the computer and `lab.local` is in good condition |
| `whoami` | `client01\administrator`, the local administrator account, not a domain account |
| `ping dc01` | Resolved to `dc01.lab.local` at `192.168.161.128`, 4 of 4 replies, under 1 ms, TTL 128 |
| DNS client | `Ethernet0` uses `192.168.161.128` (DC01) as its only DNS server |

The loopback entry is empty, which is normal for an adapter that carries no traffic. A domain member needs a resolver that knows the domain's DNS zone. A public resolver cannot answer for `lab.local`, so a member pointed at one cannot find its domain controller.

The ping proves reachability and nothing else: ICMP can be blocked while Active Directory works fine, and a ping can succeed while authentication is broken.

![DNS client baseline](screenshots/01_dns_client_baseline.png)

### 3.2 Compare host lookups with service lookups
DNS answers two different questions. An **A record** turns a server's name into its IP address, like a contact card giving a phone number. A computer joining or signing in to a domain does not start out knowing which server is the domain controller, so it asks a different question: *which server handles sign-ins and directory lookups for this domain?* **SRV records** answer that by naming the server and the port it listens on.

```powershell
Resolve-DnsName dc01.lab.local -Type A | Format-Table; Resolve-DnsName _ldap._tcp.dc._msdcs.lab.local -Type SRV | Format-Table; Resolve-DnsName _kerberos._tcp.lab.local -Type SRV | Format-Table
```

| Lookup | Answer |
|---|---|
| A record, `dc01.lab.local` | `192.168.161.128` (TTL 3600) |
| SRV, `_ldap._tcp.dc._msdcs.lab.local` | `dc01.lab.local`, port `389` (priority 0, weight 100, TTL 600) |
| SRV, `_kerberos._tcp.lab.local` | `dc01.lab.local`, port `88` (priority 0, weight 100, TTL 600) |

Each SRV answer also carries an **Additional** entry: DC01's address, which the DNS server includes to save the client a second lookup. A host lookup succeeding does not prove the service records exist. If the SRV records were missing, Windows could not find a domain controller even though every server's address resolved correctly.

![A and SRV lookups](screenshots/02_a_and_srv_lookups.png)

### 3.3 Inspect the records on DC01
On DC01, opened **DNS Manager** and looked at the same records from the server side, without changing anything.

Under **Forward Lookup Zones > lab.local > _tcp** there are four service records, all priority 0, weight 100, host `dc01.lab.local`:

| Record | Port | Service |
|---|---|---|
| `_gc` | 3268 | Global Catalog |
| `_kerberos` | 88 | Kerberos |
| `_kpasswd` | 464 | Kerberos password change |
| `_ldap` | 389 | LDAP |

I opened `_kerberos` and confirmed protocol `_tcp`, port `88` and host `dc01.lab.local.`.

![Kerberos SRV record in DNS Manager](screenshots/03_srv_kerberos_records.png)

The controller-location records live in a separate zone: **_msdcs.lab.local > dc > _tcp**. It holds `_kerberos` (88) and `_ldap` (389), and I opened `_ldap` to confirm protocol `_tcp`, port `389` and host `dc01.lab.local.`. Both screens match the PowerShell output from 3.2 exactly. I cancelled out of every Properties window and did not delete or recreate any locator record, because Active Directory registers them itself.

![LDAP locator record in DNS Manager](screenshots/04_srv_ldap_locator_record.png)

### 3.4 Ask Windows to discover the controller
Back on `CLIENT01`, asked Windows to find a domain controller from scratch and tested the two ports the SRV records advertised:

```powershell
nltest /dsgetdc:lab.local /force; Test-NetConnection dc01.lab.local -Port 88; Test-NetConnection dc01.lab.local -Port 389
```

`nltest` returned `\\DC01.lab.local` at `192.168.161.128` for domain and forest `lab.local` in `Default-First-Site-Name`, and ended with *The command completed successfully*. The flags list what DC01 offers, including `PDC`, `GC`, `DS`, `LDAP`, `KDC`, `TIMESERV` and `WRITABLE`. Both `Test-NetConnection` checks reported `TcpTestSucceeded: True` from source address `192.168.161.129`.

These checks cover only the ports they named. They do not prove every Active Directory protocol works, which is why each later step checks a different piece of evidence.

![Domain controller discovery and port checks](screenshots/05_nltest_and_port_checks.png)

### 3.5 Create the standard test identity
On DC01, created an OU named `Authentication Lab` directly under the domain with accidental-deletion protection enabled, then created `Riley Morgan` inside it with logon name `riley.morgan` at `@lab.local` (pre-Windows 2000 name `LAB\riley.morgan`). The password went into my password manager.

For this lab only, I cleared *User must change password at next logon*, for the same reason as in the previous lab: Remote Desktop checks the password before it draws a desktop, so a forced change at first sign-in can leave nowhere to type the new one. The other account options (cannot change password, never expires, disabled) stay unchecked. A real environment would use its approved temporary-password process. Riley is a standard user and is not in any administrator group, so every result below reflects ordinary user rights.

![Riley Morgan's account](screenshots/06_riley_account.png)

### 3.6 Let Riley sign in to CLIENT01
On `CLIENT01`, opened **Computer Management > Local Users and Groups > Groups > Remote Desktop Users** and added `riley.morgan` with the location set to `lab.local`. The group now lists `ajohnson`, `bmartinez`, `cwalker` and `maya.chen` from the earlier labs, plus `riley.morgan`. The Administrators group is unchanged.

![Remote Desktop Users group](screenshots/07_rdp_users_group.png)

The dialog itself warns that group membership changes do not take effect until the user next signs in, which is the same access-token behavior from the previous lab. I signed the administrator out and connected to `CLIENT01` as `LAB\riley.morgan`.

### 3.7 Read the ticket cache in Riley's own session
In an ordinary PowerShell window, not elevated, inside Riley's session:

```powershell
hostname; whoami; klist
```

The output shows `CLIENT01`, `lab\riley.morgan` and **6 cached tickets**. Tickets #0 and #1 have the server `krbtgt/LAB.LOCAL @ LAB.LOCAL`. That is the **ticket-granting ticket (TGT)**: proof, issued after sign-in, that Riley already authenticated, which she can then exchange for tickets to individual services. This one runs from 18:50:28 to 4:50:28 the next morning (10 hours) and is renewable until 12/31 (7 days), with AES-256 encryption and `DC01` as the KDC called.

![Riley's ticket-granting ticket](screenshots/08_riley_klist_tgt.png)

`klist` reads the cache of the logon session it runs in. An administrator window or any other elevated session has its own cache, so running it there would be evidence about a different identity.

### 3.8 Request and use a service ticket
A service ticket works like a temporary access badge for one specific service. In the same non-elevated window, I asked for a ticket to DC01's file-sharing service, used that service to read the SYSVOL share, and then checked the cache:

```powershell
klist get cifs/dc01.lab.local; Get-ChildItem \\dc01.lab.local\SYSVOL; klist
```

The ticket request completed, the SYSVOL listing returned the `lab.local` domain folder, and the cache holds a ticket whose server begins with `cifs/`. Windows displayed it in its short form, `cifs/DC01 @ LAB.LOCAL`. An `LDAP/DC01.lab.local/lab.local` ticket is also in the cache, requested in the background for directory lookups. I did not edit or remove anything in SYSVOL.

![Service tickets and SYSVOL listing](screenshots/09_service_ticket_sysvol.png)

`cifs/dc01.lab.local` is a **service principal name (SPN)**: the service's registered Kerberos identity, where `cifs` is the file-sharing service (SMB) and the rest names the server running it. Three details matter when reading this evidence:
- **Use the DNS name, not the IP address.** Kerberos matches the name typed against a registered SPN, and an IP address normally does not match, so Windows can fall back to NTLM.
- **A folder opening is not proof of Kerberos.** The explicit ticket request and the cache check are the Kerberos-specific evidence.
- **A ticket is not permission.** It proves Riley's session received a ticket for that service. Normal share and file permissions still decide what she can open.

### 3.9 Purge and refresh the tickets
After closing any File Explorer windows open to DC01 (an open connection can request a ticket again immediately), cleared the cache in Riley's own session and asked for a new ticket:

```powershell
klist purge; klist get cifs/dc01.lab.local; klist
```

The output confirms *Ticket(s) purged!* and *A ticket to cifs/dc01.lab.local has been retrieved successfully.* The cache now holds only 2 tickets instead of 6: a freshly issued TGT that starts at 19:03:38 (the earlier one started at 18:50:28) and the new service ticket, this time under the full name `cifs/dc01.lab.local @ LAB.LOCAL`. Seeing both the short and full forms of the same SPN across the two runs is normal.

![Purge and refresh](screenshots/10_klist_purge_refresh.png)

Purging clears tickets only. It does not change Riley's password, and it does not refresh her group memberships, because Windows keeps those in the access token until she signs out and back in. I only ran it in this disposable test session, since it can interrupt access to resources.

### 3.10 Read the time source and status
Kerberos depends on limited ticket lifetimes and reasonably aligned clocks, so I inspected time before ever blaming it. With Riley still signed in, I opened PowerShell as administrator and entered the domain administrator credentials at the User Account Control prompt (`Lab\administrator`). That opens an elevated window without ending Riley's session.

![User Account Control prompt](screenshots/11_uac_admin_prompt.png)

```powershell
Get-Date; Get-Service W32Time | Format-Table; w32tm /query /source; w32tm /query /status; w32tm /query /configuration
```

| Value on CLIENT01 | Result |
|---|---|
| Windows Time service | Running |
| Source | `DC01.lab.local` |
| Stratum | 2 (synced by NTP from DC01) |
| Last successful sync | 12/25/2026 10:05:46 AM, about a minute before the check |
| Poll interval | 128 seconds |
| `NtpClient` type | `NT5DS`: use the Active Directory hierarchy to find a time source |

`NT5DS` is normal for a domain member, and here the member's source is the domain controller, which is what the design intends. The `VMICTimeProvider` shows as enabled in the configuration, but the source in use is DC01. The root dispersion reads about 10 seconds, which is the same value DC01 reports for itself in 3.12.

![CLIENT01 time status](screenshots/12_client_time_state_1.png)
![CLIENT01 time configuration](screenshots/13_client_time_state_2.png)

### 3.11 Compare CLIENT01's clock with DC01
From the same window, asked DC01 for five time samples without signing in to it:

```powershell
w32tm /stripchart /computer:dc01.lab.local /samples:5 /dataonly
```

The check tracked `dc01.lab.local [192.168.161.128:123]` and returned five offsets of about 0.0006 seconds each, so the two clocks agree within a fraction of a millisecond. Kerberos commonly tolerates up to five minutes of difference by default, though the effective policy can differ. Aim for synchronized clocks, not for staying just inside the tolerance, and never widen the tolerance to hide a time problem. A timeout in this check points to NTP reachability or service problems and does not measure an incorrect clock.

![Offset samples against DC01](screenshots/14_stripchart_offsets.png)

### 3.12 Understand DC01's role in time
On DC01, ran the same time commands. DC01's source is `Local CMOS Clock`, at stratum 1, with the last successful sync at 9:58:18 AM and `NtpServer` enabled. It is the only domain controller, so it holds the PDC emulator role (the `PDC` flag from 3.4) and sits at the top of the domain's time hierarchy, which is why the rest of the domain follows it.

![DC01 time status](screenshots/15_dc01_time_state_1.png)
![DC01 time configuration](screenshots/16_dc01_time_state_2.png)

A production domain needs a planned, reliable time source at this point. I did not configure an external NTP source in this lab, and I did not apply a generic registry change to DC01. The `Local CMOS Clock` source and its 10-second root dispersion are lab conditions, not a model to copy.

### 3.13 Check the computer's trust relationship
A domain user's credentials and a computer's trust in the domain are separate things. After confirming DNS and time, checked `CLIENT01`'s secure channel from the member computer itself:

```powershell
hostname; Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain | Format-Table; Test-ComputerSecureChannel -Verbose
```

The output shows `CLIENT01`, domain `lab.local`, `PartOfDomain` set to `True`, and a final `True` with the message that the secure channel is in good condition. Run this on a domain member and not on DC01, where it can produce misleading errors.

![Secure channel check](screenshots/17_secure_channel.png)

The secure channel uses the computer account's shared secret, not Riley's password, and the Netlogon service takes part in it. `True` means this member can validate its channel now. It does not mean Riley can open any particular file or that every application is healthy.

A `False` result is a starting point, not an instruction to rejoin the domain. DNS, controller reachability, service state and a machine-password mismatch can all cause it, so fix any established network or DNS problem and retest before changing identity state. If it ever fails, the next checks on the member are:

```powershell
Get-Service Netlogon; nltest /dsgetdc:lab.local /force
```

Netlogon should be running and `nltest` should locate DC01. If either fails, I would review recent Netlogon errors under **Event Viewer > Windows Logs > System**, and confirm in Active Directory Users and Computers that exactly one enabled `CLIENT01` computer account exists. Its OU does not affect the secure channel.

I did not run any repair on this healthy baseline. For reference, the repair is only for a confirmed member trust failure, after DNS, time and controller connectivity are fixed, and it prompts securely for a domain identity authorized to repair the computer account:

```powershell
Test-ComputerSecureChannel -Repair -Server dc01.lab.local -Credential (Get-Credential); Test-ComputerSecureChannel -Verbose
```

Never paste credentials into a command, and never disable or delete the computer account as a shortcut.

## 4. Key Takeaways

- Domain sign-in depends on layers in order: DNS, domain controller discovery, Kerberos, time, and the computer's trust relationship. Check them in that order, and check each with evidence for that layer.
- A host lookup (A record) and a service lookup (SRV record) answer different questions. A working A record does not prove the SRV records exist.
- A domain member must use a DNS server that knows the domain's zone, normally the domain controller. A public resolver cannot find the controller.
- A ticket-granting ticket proves a user authenticated. A service ticket is a badge for one service, identified by its SPN, and it does not grant access to every folder.
- Use the server's DNS name, not its IP address. An IP address normally does not match the SPN, so Windows may use NTLM instead of Kerberos.
- A file opening is not proof of Kerberos. The explicit ticket request and the ticket cache are.
- `klist` reads the logon session it runs in, so run it as the user you are investigating, not from an administrator window.
- Clearing tickets does not change a password or refresh group membership, because the access token updates only at the next sign-in.
- Inspect time before blaming it, compare clocks with `w32tm /stripchart`, and never widen the Kerberos tolerance to hide a problem.
- The computer's secure channel is separate from any user's password. A failed check is a starting point for DNS, connectivity and service checks, not a reason to rejoin the domain.

## 5. Troubleshooting Approach

When a domain sign-in or resource access fails, I work from the bottom of the stack up:
1. Confirm which machine and which account I am testing (`hostname`, `whoami`), and run `klist` inside the affected user's own session.
2. Check the DNS client setting with `Get-DnsClientServerAddress`. A domain member should point at the domain's DNS server.
3. Compare `Resolve-DnsName` for the host (A) and for the `_ldap` and `_kerberos` SRV records.
4. Run `nltest /dsgetdc:<domain> /force` to see which controller Windows actually finds.
5. Test the specific ports with `Test-NetConnection` (88 for Kerberos, 389 for LDAP) instead of relying on ping.
6. Check time with `w32tm /query /source` and `/status`, then compare against the controller with `w32tm /stripchart`.
7. Request a service ticket by its DNS name (`klist get cifs/<server FQDN>`) and confirm it appears in the cache.
8. Run `Test-ComputerSecureChannel` on the member, and check the Netlogon service and the System event log if it fails.
9. Repair only after the layers below are healthy, and never as a first move.

## 6. Skills Demonstrated

- Active Directory DNS: A and SRV records, the `_msdcs` zone, and reading records in both PowerShell and DNS Manager
- Domain controller discovery and verification with `nltest` and `Test-NetConnection`
- Kerberos fundamentals: TGTs, service tickets, SPNs, and reading `klist` output in the correct session
- Telling authentication evidence from authorization, and Kerberos from NTLM fallback
- Windows Time service inspection with `w32tm`, including source, stratum, offsets and the domain time hierarchy
- Computer trust and secure-channel verification, with a safe order of operations before any repair
- Creating a least-privilege test user and delegating sign-in rights through local groups
- Elevating from a standard user session without ending it

## 7. Next Steps

- Practice Active Directory backup and restore
- Link Group Policy objects and troubleshoot them with `gpresult`
- Build a small certificate authority to see how certificates fit into authentication
- Write the findings from these four labs into a quick-reference troubleshooting guide
