# Two-Factor Auth

Two-factor auth is controlled from Config Hub > Security.

## Use it for

- admin protection
- staged enforcement
- stronger account security on higher-risk installs
- reducing the damage a stolen password can do

## Current setup model

Security now treats 2FA as its own save area inside the Security section.

That means:

- **Enable 2FA** turns the feature on for the install
- **Enforcement Start Date** lets you stage when users without 2FA must enroll
- the 2FA controls are saved separately from the Identity & VPN controls

It also means 2FA policy is not just "on or off" anymore. The surrounding throttles, trusted-device behavior, and admin recovery permissions now matter too.

## Current hardening behavior

Recent versions tightened several 2FA edges:

- setup verification is rate-limited
- normal 2FA verify is rate-limited
- recovery code entry is rate-limited
- recovery codes are consumed under a lock so one code cannot succeed twice under concurrency
- trusted-device tokens are stored hashed instead of plaintext
- trusted-device trust is cleared on password security events
- disabling another user's 2FA is protected by a dedicated capability instead of broad user-edit access

## Trusted devices

Trusted devices are for convenience, not for replacing normal account security.

Important operator expectations:

- remembered devices can reduce repeat prompts for the same user
- they should still be treated as sensitive trust state
- password resets, password changes, and admin-set new passwords now clear that trust state

If a user says "I changed my password and now my trusted device is gone," that is expected.

## Recovery and staff actions

Account recovery is where 2FA policy meets support policy.

Be deliberate about:

- who can disable user 2FA
- how your support team verifies ownership before doing it
- whether your install is ready for stricter enforcement dates

For staff trust boundaries, use [Staff Permissions and Activity](Staff-Permissions-and-Activity).

## Operational advice

- enable it in a controlled rollout
- test recovery and enforcement dates before forcing it widely
- make sure your email and support paths are ready before aggressive rollout
- verify SMTP before relying on 2FA-related email workflows

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Users](Users)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
- [Email and SMTP](Email-and-SMTP)
