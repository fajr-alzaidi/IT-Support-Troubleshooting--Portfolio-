# Ticket #005 – Client Gets an APIPA Address

## 1. Ticket Information
- **Category:** Network Connectivity
- **Priority:** High
- **Device:** Windows 11 Pro
- **Status:** Resolved
- **Environment:** VirtualBox Lab (`lab.local`)

## 2. Reported Issue
The client cannot reach the server.

## 3. Troubleshooting Process

### Step 1 – Server Connectivity Test
**Command:**
`ping 192.168.10.10`

**Result:** Request timed out.

### Step 2 – IP Address Verification
**Command:**
`ipconfig`

**Result:** `169.254.237.97` (APIPA).

### Step 3 – Static IP Configuration
- IP: `192.168.10.20`
- Subnet mask: `255.255.255.0`
- DNS: `192.168.10.10`

## 4. Technical Findings
- The lab adapter had no valid IP address.
- A static IP restored connectivity.

## 5. Root Cause
The client's lab adapter had no static IP configuration, so it assigned itself an APIPA address (`169.254.x.x`).

## 6. Resolution
Set static IP `192.168.10.20`, mask `255.255.255.0`, DNS `192.168.10.10`.

## 7. Verification
The ping to `192.168.10.10` succeeded and the client joined `lab.local`.

## 8. Lessons Learned
An address starting with `169.254` means the adapter has no valid IP configuration.

## 9. Skills Practiced
- APIPA Identification
- Static IP Configuration
- Ping Testing
