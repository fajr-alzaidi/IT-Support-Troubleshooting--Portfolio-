# IT Support Troubleshooting Portfolio

Hands-on troubleshooting tickets documented from a personal home lab (VirtualBox, Windows Server 2022, Windows 11). These are lab scenarios, not production incidents.

## Lab Environment

- Windows Server 2022: Domain Controller (AD DS + DNS)
- Windows 11 Pro client
- Internal network `Labnet` (192.168.10.0/24)

## Active Directory and Group Policy

- Joined the Windows 11 Pro client to `lab.local`
- OUs (`HR`, `IT`), users and a security group (`IT-Support`)
- GPO `Block-ControlPanel` linked to the `IT` OU

## Ticket Format

Ticket information, reported issue, troubleshooting process, technical findings, root cause, resolution, verification, lessons learned, skills practiced.

## Tickets

| # | Ticket | Area | Status |
|---|---|---|---|
| 001 | [Network connectivity baseline (macOS)](Tickets/Ticket-001-Network-Connectivity.md) | Network | Investigation completed |
| 002 | [Server cannot ping its own IP](Tickets/Ticket-002-Server-Cannot-Ping-Own-IP.md) | Network | Resolved |
| 003 | [Client uses ISP DNS instead of lab DNS](Tickets/Ticket-003-Client-Uses-ISP-DNS.md) | DNS | Resolved |
| 004 | [Domain join fails on Windows 11 Home](Tickets/Ticket-004-Domain-Join-Fails-Windows-Home.md) | Active Directory | Resolved |
| 005 | [Client gets an APIPA address](Tickets/Ticket-005-Client-Gets-APIPA-Address.md) | Network | Resolved |
| 006 | [Domain unavailable at sign-in](Tickets/Ticket-006-Domain-Unavailable-At-Sign-In.md) | Active Directory | Resolved |
| 007 | [User password reset](Tickets/Ticket-007-Password-Reset.md) | Account Management | Resolved |

## Planned Tickets

- DHCP: client gets no address from the server
- Windows login: locked-out account
- Shared folder: Access Denied (permissions)
- Group Policy not applying
- Printer troubleshooting

## Goals

- Practice systematic troubleshooting.
- Document each issue so it can be reproduced.

