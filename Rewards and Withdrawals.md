# Rewards and Withdrawals

This page covers the main monetization flow.

## Rewards controls

- enable rewards
- select supported models
- set payout rates
- configure payout methods
- set retention windows
- review withdrawal thresholds and supported methods

## Operational reality

When rewards are enabled, cron becomes much more important because it handles:

- queue flushing
- history rollups
- fraud score refreshes
- held earning clearance
- old fraud-event cleanup

## Withdrawal handling

- review pending withdrawals regularly
- inspect uploader context before approving suspicious requests
- cross-check rewards fraud when the payout pattern feels off

## Related pages

- [Rewards Fraud](Rewards-Fraud)
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
- [Config Hub Reference](Config-Hub-Reference)
