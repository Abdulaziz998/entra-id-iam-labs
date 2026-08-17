# Least-Privilege RBAC Validation

## Objective

Demonstrate delegated administration and separation of duties using a limited IAM administrator account.

## Expected Evidence

Save RBAC and delegated-administration screenshots in:

```text
screenshots/least-privilege-rbac/
```

Recommended filenames:

```text
01-enterprise-user-directory.png
02-department-security-groups.png
03-user-administrator-role-assignment.png
04-user-administrator-role-verification.png
05-iam-admin-login.png
06-user-admin-edit-user-test.png
07-user-admin-global-admin-denied.png
```

## What This Proves

- Administrative permissions were delegated instead of using Global Administrator for every task.
- The IAM administrator account could perform appropriate user-management actions.
- The IAM administrator account could not manage Global Administrator-protected assignments.
- Least privilege and separation of duties were validated through a denied-access test.

## Evidence Screenshots

### Role Assignment Audit Log

![Role assignment audit log](../../screenshots/least-privilege-rbac/01-role-assignment-audit-log.png)

### Role Assignment Target

![Role assignment target](../../screenshots/least-privilege-rbac/02-role-assignment-target.png)

### User Administrator Role Change

![User Administrator role change](../../screenshots/least-privilege-rbac/03-user-administrator-role-change.png)

### Global Admin Assignment Denied

![Global admin assignment denied](../../screenshots/least-privilege-rbac/04-global-admin-assignment-denied.png)

### Audit Log Access Denied

![Audit log access denied](../../screenshots/least-privilege-rbac/05-audit-log-access-denied.png)

### User Administrator Role Assignment

![User Administrator role assignment](../../screenshots/least-privilege-rbac/08-user-administrator-role-assignment.png)

### User Administrator Role Verification

![User Administrator role verification](../../screenshots/least-privilege-rbac/09-user-administrator-role-verification.png)

### IAM Admin Login

![IAM admin login](../../screenshots/least-privilege-rbac/10-iam-admin-login.png)

### User Admin Edit User Test

![User admin edit user test](../../screenshots/least-privilege-rbac/11-user-admin-edit-user-test.png)

### User Admin Global Admin Denied

![User admin global admin denied](../../screenshots/least-privilege-rbac/12-user-admin-global-admin-denied.png)

## Portfolio Explanation

I tested delegated administration by assigning the User Administrator role to a separate IAM administrator account. The account could perform user-administration tasks but was denied access to Global Administrator-protected role assignment functionality. This validates least-privilege access and separation of duties.
