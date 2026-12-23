# Ticket #007 – User Password Reset

## 1. Ticket Information
- **Category:** Account Management
- **Priority:** Medium
- **Device:** Windows Server 2022
- **Status:** Resolved
- **Environment:** VirtualBox Lab (`lab.local`)

## 2. Reported Issue
A user needs a new password (practice scenario).

## 3. Troubleshooting Process

### Step 1 – Locate the Account
Open **Active Directory Users and Computers** and select the user in the `IT` OU.

### Step 2 – Reset Password
Right-click the user, then select **Reset Password**.

## 4. Technical Findings
- The new password worked on a domain-joined device.

## 5. Root Cause
The user needed a new password (practice scenario).

## 6. Resolution
Reset the password in Active Directory Users and Computers.

## 7. Verification
The user signed in on the Windows 11 client with the new password.

![Screenshot](../screenshots/ticket-007-ahmed-login.png)

## 8. Lessons Learned
Domain passwords are managed centrally on the Domain Controller.

## 9. Skills Practiced
- User Account Management
- Password Reset
- Active Directory
