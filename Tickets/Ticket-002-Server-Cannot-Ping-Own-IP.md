# Ticket #002 – Server Cannot Ping Its Own IP Address

## 1. Ticket Information
- **Category:** Network Connectivity
- **Priority:** High (blocks all lab communication)
- **Device:** Windows Server 2022 (VirtualBox VM, Domain Controller)
- **Status:** Resolved
- **Environment:** Personal lab, Internal Network `Labnet` (192.168.10.0/24)

## 2. Reported Issue
The server could not ping its own Labnet address `192.168.10.10`, and the Windows 11 client's ping to it timed out.

## 3. Troubleshooting Process

### Step 1 – Adapter Status
**Command:** `Get-NetAdapter`
**Result:** Ethernet and Ethernet 2 both Up.
**Status:** Normal.

### Step 2 – IPv4 Addresses
**Command:** `Get-NetIPAddress -AddressFamily IPv4`
**Result:** An address was listed under Ethernet 2.
**Status:** Looked plausible, value not yet checked closely.

### Step 3 – Network Profile
**Command:** `Get-NetConnectionProfile`
**Result:** Ethernet 2 was Public; changed to Private.
**Status:** Changed, ping still failed.

### Step 4 – Firewall
**Command:** `Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In`
**Result:** ICMPv4 echo rule enabled.
**Status:** Ping still failed.

### Step 5 – Routing
**Command:** `route print`
**Result:** On-link entry present for the Labnet subnet.
**Status:** Normal.

### Step 6 – Services
**Commands:** `Get-Service DNS`, `Get-Service NTDS`
**Result:** Both Running.
**Status:** Normal.

### Step 7 – Exact Configured Value
**Command:**
`Get-NetIPAddress -InterfaceAlias "Ethernet 2" -AddressFamily IPv4 | Format-List IPAddress,PrefixLength,AddressState,SkipAsSource`

**Result:** `IPAddress: 198.168.10.10`, `PrefixLength: 24`, `AddressState: Preferred`
**Status:** Fault found.

## 4. Technical Findings
- Adapter, profile, firewall, routing and services were all healthy.
- The address was in a valid state, but it was the wrong address.
- The failure had nothing to do with Active Directory or the firewall.

## 5. Root Cause
Typo in the static IP: `198.168.10.10` was configured instead of `192.168.10.10`.

## 6. Resolution
```powershell
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.10.10 -PrefixLength 24
Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 198.168.10.10
```

## 7. Verification
`ping 192.168.10.10` succeeded on the server, and later from the client with 0% loss.

## 8. Lessons Learned
- Read the exact configured value before changing settings.
- A host that cannot ping its own address points to its own configuration.
- Add the correct value first, then remove the wrong one.

## 9. Skills Practiced
- PowerShell network cmdlets
- Systematic elimination of causes
- Static IP configuration
- Windows Firewall and network profiles
- 
