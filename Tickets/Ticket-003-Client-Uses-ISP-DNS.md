# Ticket #003 – Client Cannot Resolve the Domain (Uses ISP DNS)

## 1. Ticket Information
- **Category:** DNS Troubleshooting
- **Priority:** High (blocks domain join)
- **Device:** Windows 11 VM with two adapters (NAT + Labnet)
- **Status:** Resolved
- **Environment:** Personal lab, DNS server `192.168.10.10`, domain `lab.local`

## 2. Reported Issue
`nslookup lab.local` on the client failed with "Non-existent domain".

## 3. Troubleshooting Process

### Step 1 – Connectivity to the DNS Server
**Command:** `ping 192.168.10.10`
**Result:** 4 sent, 4 received, 0% loss.
**Status:** Successful.

### Step 2 – Set the DNS Server on the Lab Adapter
**Command:** `Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 192.168.10.10`
**Result:** No error.
**Status:** Applied.

### Step 3 – Test Resolution
**Command:** `nslookup lab.local`
**Result:** The query was answered by the ISP's DNS server: "Non-existent domain".
**Status:** Failed.

### Step 4 – Query the Lab DNS Server Directly
**Command:** `nslookup lab.local 192.168.10.10`
**Result:** `lab.local` resolved to `192.168.10.10`.
**Status:** Successful. The server and its zone were healthy, so the problem was on the client.

### Step 5 – Adjust Adapter Priority
**Command:** `Set-NetIPInterface -InterfaceAlias "Ethernet 2" -InterfaceMetric 5`
**Result:** No output (success).

### Step 6 – Re-test
**Command:** `nslookup lab.local`
**Result:** Answered by `192.168.10.10`.
**Status:** Successful.

## 4. Technical Findings
- Network connectivity to the DNS server was fine.
- The DNS server and the `lab.local` zone worked.
- The client was asking the ISP's DNS server first.

## 5. Root Cause
The client has two adapters. The NAT adapter had a lower interface metric, so Windows preferred it and queried the ISP's DNS server, which does not know `lab.local`.

## 6. Resolution
Lowered the Labnet adapter's interface metric to 5 so its DNS server is queried first.

## 7. Verification
`nslookup lab.local` returned the server's addresses from `192.168.10.10`.

## 8. Lessons Learned
- `nslookup <name> <server>` separates a server problem from a client problem in one step.
- On multi-adapter machines, interface metric decides which DNS server is asked first.
- Observation: the lookup also returned the DC's NAT address (`10.0.2.15`). The DC registered both adapters in DNS; worth reviewing in a real environment.

## 9. Skills Practiced
- DNS client configuration
- `nslookup` with a specified server
- Interface metrics on multi-homed machines
- Isolating server-side from client-side faults

