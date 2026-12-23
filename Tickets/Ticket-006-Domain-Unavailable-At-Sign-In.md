# Ticket #006 – Domain Unavailable at Sign-In

## 1. Ticket Information
- **Category:** Active Directory
- **Priority:** High
- **Device:** Windows 11 Pro
- **Status:** Resolved
- **Environment:** VirtualBox Lab (`lab.local`)

## 2. Reported Issue
A domain sign-in fails with the message that the domain isn't available.

## 3. Troubleshooting Process

### Step 1 – Error Review
The message asks to check the connection to the organization network.

### Step 2 – Domain Controller Check
Confirm that the server is running and reachable.

## 4. Technical Findings
- The client could not contact the domain at the time of sign-in.

## 5. Root Cause
The client could not contact the domain. The exact cause was not confirmed.

## 6. Resolution
Checked that the Domain Controller was available, then retried the sign-in.

## 7. Verification
The domain sign-in succeeded.

## 8. Lessons Learned
Check that the Domain Controller is running and reachable before changing account settings.

## 9. Skills Practiced
- Active Directory Sign-In Troubleshooting
- Domain Controller Availability
