# Ticket #001 – Network Connectivity Troubleshooting

## 1. Ticket Information
- **Category:** Network Connectivity
- **Priority:** Medium
- **Device:** macOS
- **Status:** Investigation Completed
- **Environment:** Local Wi-Fi Network

## 2. Reported Issue
A user reports difficulty accessing websites despite being connected to the Wi-Fi network.

## 3. Troubleshooting Process

### Step 1 – IP Address Verification
**Command:**
`ipconfig getifaddr en0`

**Result:**
`192.168.1.248`

**Status:** Successful.

### Step 2 – Default Gateway Verification
**Command:**
`route -n get default`

**Gateway:**
`192.168.1.1`

### Step 3 – Gateway Connectivity Test
**Command:**
`ping -c 4 192.168.1.1`

**Result:**
- 4 packets transmitted.
- 4 packets received.
- 0% packet loss.

**Status:** Successful.

### Step 4 – External Connectivity Test
**Command:**
`ping -c 4 8.8.8.8`

**Result:**
- 4 packets transmitted.
- 4 packets received.
- 0% packet loss.
- Average latency: 38.483 ms.

**Status:** Successful.

### Step 5 – DNS Resolution Test
**Command:**
`ping -c 4 google.com`

**Resolved IP:** `142.251.38.14`

**Result:**
- 4 packets transmitted.
- 4 packets received.
- 0% packet loss.

**Status:** Successful.

### Step 6 – DNS Configuration Check
**Command:**
`ipconfig getpacket en0`

**DHCP-provided DNS Servers:**
- `86.51.35.24`
- `86.51.34.24`

**Status:** DNS servers received through DHCP.

## 4. Technical Findings
- The device successfully obtained a private IP address.
- The default gateway was reachable.
- External IP connectivity was successful.
- DNS name resolution was successful.
- No packet loss was observed during the tests.

## 5. Final Diagnosis
No network connectivity or DNS failure was detected during testing.

Further investigation is required to reproduce the reported issue and identify its root cause.

## 6. Skills Practiced
- IP Configuration
- Default Gateway Troubleshooting
- ICMP and Ping Testing
- DNS Resolution
- DHCP Configuration Analysis
- Network Troubleshooting
