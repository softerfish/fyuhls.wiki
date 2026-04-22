# Rewards Fraud

Rewards Fraud is the scoring and review layer for monetized download activity.

## What it does

- records session and event signals
- scores suspicious patterns
- holds or flags earnings
- supports review and later clearance
- keeps referral child earnings aligned with the parent earning lifecycle

## Important operators signals

- repeated network patterns
- suspicious downloader behavior
- high-risk held earnings
- sessions that do not match expected completion behavior

## Background jobs

When rewards are enabled, cron should run:

- `fraud_scores`
- `fraud_clearance`
- `fraud_cleanup`

If those tasks stay at `Never`, check the live cron path and make sure the deployed `src/Cron/Run.php` is the current one.

## Parent and child earning behavior

Recent releases tightened the relationship between:

- the parent earning for the uploader
- any child referral earning created from that parent

In practice, that means:

- if the parent earning is held, the referral earning should also be held
- if the parent clears, the referral child should clear with it
- if the parent is cancelled or reversed, the referral child should also be cancelled or reversed

If a pentest or support report shows those states drifting apart, treat it as a payout-integrity issue, not just a reporting bug.

## Best practice

- do not treat fraud signals as only a one-time setup
- review holds and patterns regularly
- combine fraud review with withdrawals review for suspicious accounts
- test one real PPD reward and one real PPS reward after changing monetization logic so you can confirm that fraud hold and release behavior still matches expectations
