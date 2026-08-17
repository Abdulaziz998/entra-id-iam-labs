# Leaver Workflow

## Objective

Offboard Sarah Ali by disabling the account, revoking active sessions, removing group access, and validating the results with Microsoft Entra audit logs.

## Expected Evidence

Save the strongest Leaver screenshots in:

```text
screenshots/leaver/
```

Recommended filenames:

```text
01-leaver-before-account-enabled.png
02-leaver-account-disabled.png
03-leaver-signin-sessions-revoked.png
04-leaver-group-access-removed.png
05-audit-group-removal-success.png
06-audit-it-department-removal-details.png
07-leaver-audit-log-summary.png
```

Optional extra evidence:

```text
04-audit-disable-account.png
05-audit-revoke-sessions-token.png
```

Use these only if they are clearer than the screenshots above or if you want a more detailed audit-evidence section.

## What This Proves

- The account existed and was enabled before offboarding.
- The account was disabled during offboarding.
- Sign-in sessions were revoked to reduce active-session risk.
- Department group access was removed.
- Audit logs confirmed the access removal.
- Audit details identified `IT-Department` as the removed group.

## Evidence Screenshots

### Account Enabled Before Offboarding

![Account enabled before offboarding](../../screenshots/leaver/01-leaver-before-account-enabled.png)

### Account Disabled

![Account disabled](../../screenshots/leaver/02-leaver-account-disabled.png)

### Sign-In Sessions Revoked

![Sign-in sessions revoked](../../screenshots/leaver/03-leaver-signin-sessions-revoked.png)

### Group Access Removed

![Group access removed](../../screenshots/leaver/04-leaver-group-access-removed.png)

### Audit Disable Account

![Audit disable account](../../screenshots/leaver/04-audit-disable-account.png)

### Audit Group Removal Success

![Audit group removal success](../../screenshots/leaver/05-audit-group-removal-success.png)

### Audit Revoke Sessions Token

![Audit revoke sessions token](../../screenshots/leaver/05-audit-revoke-sessions-token.png)

### Audit IT-Department Removal Details

![Audit IT-Department removal details](../../screenshots/leaver/06-audit-it-department-removal-details.png)

### Leaver Audit Log Summary

![Leaver audit log summary](../../screenshots/leaver/07-leaver-audit-log-summary.png)

## Screenshots to Delete or Exclude

Do not use weak or duplicate screenshots in the final GitHub repo:

```text
Sarah Target(s) UPN/Object ID only screenshot
Generic Update user audit screenshot
Target(s) Group ID only screenshot
Duplicate Sarah audit-log list screenshot
```

These screenshots do not clearly prove the IAM action when stronger audit evidence is available.

## Portfolio Explanation

In this phase, I completed an employee offboarding workflow in Microsoft Entra ID. I disabled the user account, revoked sign-in sessions, removed group-based access, and validated the action through audit logs. This demonstrates the Leaver stage of the identity lifecycle and shows the importance of both enforcement and auditability in IAM operations.
