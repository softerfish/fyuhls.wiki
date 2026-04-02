# rewards and withdrawals guide

This guide covers uploader earnings, reward rules, hold behavior, and withdrawal handling.

## before enabling rewards

Confirm all of this first:

1. cron is healthy
2. downloads are configured the way you want to measure them
3. rewards fraud settings are reviewed
4. withdrawal methods are realistic
5. SMTP works for notification emails

## enabling rewards

1. Open `Admin > Config Hub > Monetization`.
2. Turn on `Enable Rewards`.
3. Choose the monetization model.
4. Set payout methods.
5. Review fraud settings before opening rewards publicly.

## core reward controls

Important controls usually include:

- IP reward cap
- minimum or maximum file size
- minimum download progress
- earnings caps by IP, file, and user
- guest-only reward counting
- proxy/VPN counting rules

## hold behavior

A hold period keeps earnings from clearing immediately.

Use it when:

- the site is public
- abuse risk is real
- you want time for fraud scoring and admin review

## withdrawal review flow

1. User requests withdrawal.
2. Admin reviews it in `Admin > Withdrawals`.
3. Check reward quality and fraud history.
4. Approve, reject, or mark paid.
5. Add an internal note when the action matters.

## good launch defaults

1. keep rewards enabled only if you can review them
2. keep the hold period on
3. keep fraud protection on
4. start with a limited set of payout methods
