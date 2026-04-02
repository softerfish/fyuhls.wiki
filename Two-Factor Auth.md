# two-factor authentication guide

This guide covers the built-in two-factor authentication system in fyuhls.

## what 2fa protects

2FA adds a second factor beyond the password.

It is especially important for:

- admins
- payout-eligible users
- staff accounts
- any user with financial or moderation access

## basic setup

1. Open `Admin > Config Hub > Security > Identity & VPN`.
2. Turn on `Enable 2FA`.
3. Save.
4. Test enrollment with a non-critical account first.

## enforcement

You can keep 2FA optional or enforce it starting on a future date.

### enforcement start date

- before the date, users can choose whether to enroll
- after the date, users without 2FA are pushed into setup

## recommended rollout

1. enroll admins first
2. test recovery handling internally
3. announce the future enforcement date if you plan to require it
4. only then set the enforcement date
