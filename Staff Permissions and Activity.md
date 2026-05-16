# Staff Permissions and Activity

fyuhls now has a real staff-capability layer instead of the older all-or-nothing admin model.

This page is the operator guide for:

- staff roles
- capability overrides
- protected high-risk actions
- staff activity review

## Roles

Current staff-capable roles include:

- `admin`
- `moderator`

The `moderator` role exists for moderation, abuse, and review-heavy work without granting the full reach of a broad admin account.

## Why this matters

The staff-permission layer helps split work cleanly.

Examples:

- a moderator can review abuse or moderation work without getting broad config control
- a finance-trusted admin can issue manual credit without every staff account getting that power
- a narrower staff member can view activity or system state without seeing every monetization control

## Important capabilities

Some of the higher-impact capabilities now worth understanding include:

- `staff.manage_permissions`
- `staff.activity.view`
- `earnings.credit_manual`
- `users.2fa_reset`

These exist so sensitive actions can be granted deliberately instead of being implied by a broad admin label.

### Manual credit

Manual account credit no longer rides on generic withdrawals management.

If a staff member needs to issue bonus or wallet-style credit directly, they need the dedicated manual-credit capability.

### Two-factor reset

Disabling another user's 2FA is treated as a separate high-trust action.

Do not hand this out casually. It is part of account-recovery and takeover-risk management.

## User management impact

The Users area now behaves differently depending on staff capabilities.

That affects whether a staff member can:

- create admins or moderators
- edit protected staff accounts
- assign or fine-tune permissions
- issue manual credit
- disable user 2FA

If a staff member says "the section is missing," check permissions before assuming the UI is broken.

## Staff Activity

`/admin/staff-activity` is the operator timeline for what admins and moderators have been doing.

Use it to review:

- role changes
- permission changes
- moderation actions
- user-management actions
- other high-impact staff workflows

It is especially helpful when:

- support history feels incomplete
- a payout or moderation decision needs context
- you need to confirm which staff member changed something

## Best practices

- keep moderator accounts narrower than admin accounts
- treat manual credit and 2FA reset as deliberate trust boundaries
- review Staff Activity regularly if multiple admins share the install
- avoid using one shared admin login when the platform is actually run by several people

## Related pages

- [Admin Dashboard Guide](Admin-Dashboard-Guide)
- [Config Hub Reference](Config-Hub-Reference)
- [Rewards and Withdrawals](Rewards-and-Withdrawals)
- [Requests and Compliance](Requests-and-Compliance)
