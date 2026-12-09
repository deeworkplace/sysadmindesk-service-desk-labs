# Lab 01 – New Employee Account Provisioning (Active Directory)

## Overview

**Platform:** SysAdminDesk (ticket scenario)  
**Category:** Service Desk / User Provisioning  
**Tools:** Active Directory Users and Computers, PowerShell  
**Environment:** Windows Server / Active Directory  
**Status:** Completed

## Scenario

A new paralegal, Jordan Lee, was scheduled to start in the Legal department at Northstar Technology. HR had provided the employee's username and temporary password, but Jordan could not sign in to the assigned Windows laptop.

The requester also indicated that Jordan needed access to the Legal contracts shared folder.

The ticket required investigating the account, reviewing group memberships, identifying missing access, enabling the account, assigning the appropriate security group, and verifying the changes.

## Ticket Information

| Field | Details |
|---|---|
| Ticket | Our new paralegal cannot sign in |
| Requester | Morgan Reed |
| Department | Legal |
| Requester username | mreed |
| Location | Head office, 4th floor |
| Device | LAPTOP-0142 |
| Affected user | Jordan Lee |
| Username | jlee |
| Job title | Paralegal |

## 1. Initial Account Investigation

Retrieved Jordan's Active Directory account information using PowerShell.

**Command:**

```powershell
Get-ADUser jlee -Properties Enabled,LockedOut,Title,Department,Manager,WhenCreated,PasswordLastSet |
Select-Object Name,SamAccountName,Enabled,LockedOut,Title,Department,Manager,WhenCreated,PasswordLastSet
```

**Findings:**

- Account was disabled.
- Account was not locked out.
- Department: Legal.
- Job title: Paralegal.
- Manager: Morgan Reed (mreed).
- Password change at next logon was configured.

![Jordan Lee - AD Account Investigation](../screenshots/01-jordan-lee-ad-account-investigation.jpg)

## 2. Employee Group Membership Review

Reviewed Jordan's existing Active Directory group memberships.

**Command:**

```powershell
Get-ADPrincipalGroupMembership jlee
```

**Findings:**

- GG-M365-E3
- GG-Printers-HQ
- Domain Users

Jordan had the baseline employee group memberships but was not yet a member of GG-Legal.

![Jordan Lee - Group Membership](../screenshots/02-jordan-lee-group-membership-review.jpg)

## 3. Manager Group Membership Review

Reviewed Morgan Reed's Active Directory group memberships.

**Command:**

```powershell
Get-ADPrincipalGroupMembership mreed
```

**Finding:**

Morgan Reed was a member of GG-Legal, the group used for access to the Legal contracts share.

![Morgan Reed - Legal Group Membership](../screenshots/03-morgan-reed-manager-group-membership-review.jpg)

## 4. Account Enablement

Enabled Jordan's disabled Active Directory account.

**Command:**

```powershell
Enable-ADAccount jlee
```

![Jordan Lee - Account Enabled](../screenshots/04-jordan-lee-account-enabled.jpg)

## 5. Legal Security Group Assignment

Added Jordan to the GG-Legal security group.

**Command:**

```powershell
Add-ADGroupMember GG-Legal -Members jlee
```

![Jordan Lee - Legal Group Added](../screenshots/05-jordan-lee-legal-group-membership-added.jpg)

## 6. Post-Change Verification

Checked Jordan's account information and group memberships after the changes.

**Commands:**

```powershell
Get-ADUser jlee -Properties MemberOf

```

**Verification checklist:**

- Account is enabled.
- Password change requirement remains configured.
- GG-Legal membership is present.
- Existing GG-M365-E3 and GG-Printers-HQ memberships are retained.

![Jordan Lee - Final Verification](../screenshots/06-jordan-lee-account-verification.jpg)

## 7. Work Notes

**CAUSE:**

Jordan's Active Directory account was disabled, preventing the employee from signing in. Jordan was also missing membership in GG-Legal, the security group designated for access to the Legal contracts share.

**CHANGE:**

Enabled Jordan's Active Directory account and added the account to GG-Legal.

**CHECK:**

Verified that the account is enabled and the required GG-Legal membership is present. Existing baseline group memberships were retained.

**FOLLOW UP:**

Jordan must sign in using the temporary password provided by HR and create a new password when prompted. After signing in, the employee should verify access to the Legal contracts share and report any access issues through the ticket.

## 8. Resolution

**Resolution code:** Configuration corrected

**Resolution summary:** Account enabled and required Legal security group membership assigned.

**User follow-up:** Employee must complete the initial sign-in, change the temporary password, and verify access to the contracts share.

**Outcome:** Account provisioning and group membership changes completed. Successful sign-in and actual folder access require end-user verification.

## Skills Demonstrated

- Active Directory user account investigation
- PowerShell account management
- User account enablement
- Security group membership management
- Access provisioning
- Group membership review
- Post-change verification
- Service Desk ticket documentation
- User-facing resolution communication

## Key Takeaways

This exercise demonstrated a new employee provisioning workflow using Active Directory and PowerShell.

It reinforced the importance of investigating account status, reviewing existing group memberships, identifying missing access, performing the required changes, and verifying the results before resolving a ticket.
