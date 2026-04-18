# Rewards Fraud

Rewards Fraud is the scoring and review layer for monetized download activity.

## What it does

- records session and event signals
- scores suspicious patterns
- holds or flags earnings
- supports review and later clearance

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

## Best practice

- do not treat fraud signals as only a one-time setup
- review holds and patterns regularly
- combine fraud review with withdrawals review for suspicious accounts
