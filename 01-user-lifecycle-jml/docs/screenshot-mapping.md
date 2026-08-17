# Screenshot Mapping Guide

Use this guide after placing the original screenshots in:

```text
screenshots/raw/
```

Rename and move each screenshot into the matching final folder.

## Leaver Screenshots

| What the screenshot shows | Final filename | Final folder | Decision |
|---|---|---|---|
| Sarah Ali overview before offboarding, account status enabled | `01-leaver-before-account-enabled.png` | `screenshots/leaver/` | Keep |
| Sarah Ali overview after offboarding, account status disabled | `02-leaver-account-disabled.png` | `screenshots/leaver/` | Keep |
| Green notification showing sign-in sessions revoked for Sarah Ali | `03-leaver-signin-sessions-revoked.png` | `screenshots/leaver/` | Keep |
| Sarah Ali Groups page showing IT-Department removed and no group memberships | `04-leaver-group-access-removed.png` | `screenshots/leaver/` | Keep |
| Audit Log Details showing Remove member from group, status Success | `05-audit-group-removal-success.png` | `screenshots/leaver/` | Keep |
| Audit Log Details modified properties showing Group.DisplayName old value `IT-Department` | `06-audit-it-department-removal-details.png` | `screenshots/leaver/` | Keep |
| Sarah Ali Audit Logs list showing Disable account, Remove member, Add member, Update token timestamp | `07-leaver-audit-log-summary.png` | `screenshots/leaver/` | Keep |
| Audit Log Details showing Disable account, status Success, around 8/12/2026 10:27 PM | `04-audit-disable-account.png` | `screenshots/leaver/` | Optional keep |
| Audit detail showing Update StsRefreshTokenValidFrom Timestamp, status Success, around 10:30 PM | `05-audit-revoke-sessions-token.png` | `screenshots/leaver/` | Optional keep |
| Target(s) tab showing only Sarah UPN/Object ID | Do not use | Keep only in `screenshots/raw/` or delete later | Exclude |
| Generic Update user audit event | Do not use | Keep only in `screenshots/raw/` or delete later | Exclude |
| Target(s) tab showing mostly group/object ID without clear group name | Do not use | Keep only in `screenshots/raw/` or delete later | Exclude |

## Mover Screenshots

| What the screenshot shows | Final filename | Final folder | Decision |
|---|---|---|---|
| Sarah before mover with original department group membership | `01-before-mover-original-group-membership.png` | `screenshots/mover/` | Keep if available |
| IT-Department group selected or prepared for assignment | `02-it-department-group-selected.png` | `screenshots/mover/` | Keep if available |
| Sarah added to IT-Department | `03-it-department-membership-added.png` | `screenshots/mover/` | Keep |
| Old department access removed | `04-old-department-access-removed.png` | `screenshots/mover/` | Keep if available |
| Existing file named `05-mover-it-group-audit-target.png` | `05-mover-it-group-audit-target.png` | `screenshots/mover/` | Keep |
| Existing file named `05-security-group-membership-verification.png`, showing John Smith as IT-Department member | `06-it-department-membership-verification.png` | `screenshots/mover/` or `screenshots/least-privilege-rbac/` | Rename |

## Joiner Screenshots

| What the screenshot shows | Final filename | Final folder | Decision |
|---|---|---|---|
| Enterprise user directory or user list overview | `01-enterprise-user-directory.png` | `screenshots/joiner/` | Keep |
| Sarah Ali user account created | `02-sarah-account-created.png` | `screenshots/joiner/` | Keep |
| Sarah Ali overview showing account enabled | `03-account-enabled.png` | `screenshots/joiner/` | Keep if it represents the Joiner stage |
| Initial department group assigned to Sarah | `04-initial-department-group-assigned.png` | `screenshots/joiner/` | Keep |
| Audit Log Details showing Add user, status Success | `05-joiner-audit-add-user-success.png` | `screenshots/joiner/` | Keep if available |
| Audit Log Details showing Add member to group, status Success | `06-joiner-audit-add-member-to-group.png` | `screenshots/joiner/` | Keep if available |

## Password Management Screenshots

| What the screenshot shows | Final filename | Final folder | Decision |
|---|---|---|---|
| Existing file named `06-password-reset-audit-log.png` | `07-password-reset-audit-log.png` | `screenshots/password-management/` | Keep and rename |
| Existing file named `07-password-reset-target.png` | Do not use | Keep only in `screenshots/raw/` or delete later | Exclude |

## Least-Privilege RBAC Screenshots

| Current or visible screenshot | Final filename | Final folder | Decision |
|---|---|---|---|
| Existing file named `06-enterprise-user-directory.png` | `01-enterprise-user-directory.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `07-department-security-groups.png` | `02-department-security-groups.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `08-user-administrator-role-assignment.png` | `03-user-administrator-role-assignment.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `09-user-administrator-role-verification.png` | `04-user-administrator-role-verification.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `10-iam-admin-login.png` | `05-iam-admin-login.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `11-user-admin-edit-user-test.png` | `06-user-admin-edit-user-test.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `12-user-admin-global-admin-denied.png` | `07-user-admin-global-admin-denied.png` | `screenshots/least-privilege-rbac/` | Keep and rename |
| Existing file named `07-password-reset-target.png` | Do not use | Keep only in `screenshots/raw/` or delete later | Exclude |

## Practical Cleanup Rule

Use `screenshots/raw/` as a holding area. Do not permanently delete anything until the final renamed screenshots are copied into their lifecycle folders and the README image links work.
