# Mover Workflow

## Objective

Update Sarah Ali's access after a department or role change by removing old access and assigning the correct new department group.

## Scenario

Sarah moves from her original department access into IT-Department access. The workflow demonstrates that access should be updated when job responsibilities change.

## Expected Evidence

Save the strongest Mover screenshots in:

```text
screenshots/mover/
```

Recommended filenames:

```text
01-before-mover-original-group-membership.png
02-it-department-group-selected.png
03-it-department-membership-added.png
04-old-department-access-removed.png
05-mover-it-group-audit-target.png
06-it-department-membership-verification.png
```

## What This Proves

- Access was changed because the user's business role changed.
- Department access was managed through security groups.
- Old access was removed instead of leaving unnecessary permissions in place.
- Audit evidence supports the access-change workflow.

## Evidence Screenshots

### HR Membership Before Move

![Sarah HR membership before move](../../screenshots/mover/01-sarah-hr-membership-before-move.png)

### IT Membership After Move

![Sarah IT membership after move](../../screenshots/mover/02-sarah-it-membership-after-move.png)

### Add IT Group Audit

![Mover add IT group audit](../../screenshots/mover/03-mover-add-it-group-audit.png)

### Remove HR Group Audit

![Mover remove HR group audit](../../screenshots/mover/04-mover-remove-hr-group-audit.png)

### IT Group Audit Target

![Mover IT group audit target](../../screenshots/mover/05-mover-it-group-audit-target.png)

### Security Group Membership Verification

![Security group membership verification](../../screenshots/mover/05-security-group-membership-verification.png)

## Portfolio Explanation

In this phase, I updated a user's department-based access by changing group membership in Microsoft Entra ID. This demonstrates the Mover stage of the identity lifecycle and shows why access reviews and access updates are important when users change roles.
