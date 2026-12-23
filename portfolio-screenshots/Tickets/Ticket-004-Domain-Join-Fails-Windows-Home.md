# Ticket #004 – Domain Join Fails: "The request is not supported"

## 1. Ticket Information
- **Category:** Active Directory
- **Priority:** High
- **Device:** Windows 11 VM (`Windows11Client`)
- **Status:** Resolved
- **Environment:** Personal lab, domain `lab.local`, client `192.168.10.20`

## 2. Reported Issue
Joining the client to the domain failed.

## 3. Troubleshooting Process

### Step 1 – Attempt the Join
**Command:** `Add-Computer -DomainName lab.local -Credential lab\Administrator`
**Result:** `The request is not supported` (`FailToJoinDomainFromWorkgroup`).
**Status:** Failed.

### Step 2 – Rule Out Network and DNS
**Commands:** `ping 192.168.10.10`, `nslookup lab.local`
**Result:** Both successful.
**Status:** Network and DNS were not the cause.

### Step 3 – Check the Windows Edition
**Command:** `(Get-ComputerInfo).WindowsProductName`
**Result:** `Windows 11 Home`
**Status:** Fault found.

## 4. Technical Findings
- Connectivity and name resolution to the domain controller worked.
- The error wording pointed to a limitation of the machine itself.
- The installed edition was Home.

## 5. Root Cause
Windows 11 Home cannot join an Active Directory domain. Only Pro, Enterprise and Education can.

## 6. Resolution
Created a new VM from the multi-edition Windows 11 ISO, with unattended installation turned off, and selected **Windows 11 Pro** during setup. The first VM's installer had chosen the edition automatically.

## 7. Verification
The new Pro client (`Windows11pro`) joined `lab.local`, and a domain account signed in successfully. The new VM first needed its lab IP configured (see Ticket #005).

![Screenshot](../screenshots/ticket-004-domain-join.png)

## 8. Lessons Learned
- Check edition and system requirements before troubleshooting the network.
- When connectivity and DNS pass, inspect the endpoint itself.
- Automated installers make choices for you; confirm what they chose.

## 9. Skills Practiced
- Reading PowerShell error IDs
- Elimination of network causes
- Windows editions and domain support
- VM provisioning
