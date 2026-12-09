# Lab 01 – New Employee Account Provisioning (Active Directory)

## Overview

**Platform:** SysAdminDesk  
**Category:** Service Desk / User Provisioning  
**Tools:** Active Directory, PowerShell  
**Environment:** Windows Server / Active Directory  
**Status:** Completed

## Scenario

A new paralegal, Jordan Lee, was scheduled to start in the Legal department at Northstar Technology. HR had provided the employee's username and temporary password, but Jordan could not sign in to the assigned Windows laptop.

The requester also indicated that Jordan needed access to the Legal contracts shared folder.

The ticket required investigating the account, identifying missing access, enabling the account, assigning the appropriate security group, and verifying the changes.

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

## 1. Initial Investigation

Used PowerShell to retrieve the employee's Active Directory account information.

**Command:**

```powershell
Get-ADUser jlee -Properties *
```

**Findings:**

- Account was disabled.
- Account was not locked out.
- Password change at next logon was enabled.
- Department: Legal.
- Job title: Paralegal.
- Manager: Morgan Reed (mreed).
- No recorded successful logon.
- Existing group memberships:
  - GG-M365-E3
  - GG-Printers-HQ

**Screenshot:** `01-jordan-lee-ad-account-investigation.jpg`

## 2. Group Membership Investigation

Reviewed the employee's existing group memberships and compared them with the manager's memberships.

**Commands:**

```powershell
Get-ADPrincipalGroupMembership jlee

Get-ADPrincipalGroupMembership mreed
```

The manager, Morgan Reed, was identified as a member of GG-Legal.

Inspected the GG-Legal group:

```powershell
Get-ADGroup "GG-Legal" -Properties Description,GroupScope,GroupCategory
```

**Findings:**

- Group name: GG-Legal
- Group category: Security
- Group scope: Global
- Description: Legal team: contracts share

Jordan was not a member of GG-Legal, the group designated for access to the Legal contracts share.

**Screenshot:** `03-jordan-lee-manager-group-membership-review.jpg`

## 3. Account Provisioning

Enabled Jordan's disabled Active Directory account.

**Command:**

```powershell
Enable-ADAccount jlee
```

**Screenshot:** `04-jordan-lee-account-enabled.jpg`

## 4. Security Group Assignment

Added Jordan to the GG-Legal security group.

**Command:**

```powershell
Add-ADGroupMember GG-Legal -Members jlee
```

This assigned the group membership designated for the Legal contracts share.

**Screenshot:** `05-jordan-lee-legal-group-membership-added.jpg`

## 5. Post-Change Verification

Retrieved the account information to verify the provisioning changes.

**Command:**

```powershell
Get-ADUser jlee -Properties Enabled,ChangePasswordAtLogon,MemberOf
```

**Expected verification results:**

- Enabled: True
- ChangePasswordAtLogon: True
- GG-Legal membership present.
- Existing GG-M365-E3 and GG-Printers-HQ memberships retained.

## 6. Work Notes

**CAUSE:**

Jordan's Active Directory account was disabled, preventing the employee from signing in. Jordan was also missing membership in GG-Legal, the security group designated for access to the Legal contracts share.

**CHANGE:**

Enabled Jordan's Active Directory account and added the account to GG-Legal.

**CHECK:**

Verified that the account is enabled, the password change requirement remains enabled, and GG-Legal membership is present.

**FOLLOW UP:**

Jordan must sign in using the temporary password provided by HR and create a new password when prompted. After signing in, the employee should verify access to the Legal contracts share and report any access issues through the ticket.

## 7. Resolution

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
- Post-change verification
- Service Desk ticket documentation
- User-facing resolution communication

## Key Takeaways

This exercise demonstrated a new employee provisioning workflow using Active Directory and PowerShell.

It reinforced the importance of investigating account status, reviewing existing group memberships, identifying the appropriate access group, performing authorized changes, and verifying the results before resolving a ticket.
