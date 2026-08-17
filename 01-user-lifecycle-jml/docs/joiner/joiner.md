# Joiner Workflow

## Objective

Provision a new employee identity in Microsoft Entra ID and assign the correct starting access through department-based group membership.

## User

- Name: Sarah Ali
- Scenario role: New employee
- Starting access model: Department-based security group membership

## Expected Evidence

Save the strongest Joiner screenshots in:

```text
screenshots/joiner/
```

Recommended filenames:

```text
01-enterprise-user-directory.png
02-sarah-account-created.png
03-account-enabled.png
04-initial-department-group-assigned.png
05-joiner-audit-add-user-success.png
06-joiner-audit-add-member-to-group.png
```

## What This Proves

- A new user identity was created in Microsoft Entra ID.
- The user account was enabled and ready for use.
- Access was granted through group membership instead of direct one-off permissions.
- Audit logs can validate provisioning and group assignment activity.

## Evidence Screenshots

### User Provisioning Review

![User provisioning review](../../screenshots/joiner/01-user-provisioning-review.png)

### Provisioned User In Directory

![Provisioned user in directory](../../screenshots/joiner/02-user-provisioned-directory.png)

### User Profile Overview

![User profile overview](../../screenshots/joiner/03-user-profile-overview.png)

### Security Group Configuration

![Security group configuration](../../screenshots/joiner/04-security-group-configuration.png)

### Enterprise User Directory

![Enterprise user directory](../../screenshots/joiner/06-enterprise-user-directory.png)

### Department Security Groups

![Department security groups](../../screenshots/joiner/07-department-security-groups.png)

## Portfolio Explanation

In this phase, I created a new Microsoft Entra user and assigned access using a department-based security group. This demonstrates a standard enterprise Joiner workflow where access is granted through group-based controls that can be audited and updated later.
