# Rewards and Withdrawals

This page is the account-side operations guide for the rewards system.

Use it together with:

- [Creator Rewards](Creator-Rewards) for the public-facing explainer
- [Config Hub Reference](Config-Hub-Reference) for the admin reward settings

## What the rewards dashboard is for

The rewards dashboard is now payout-first and much more explicit about what stage a user is in.

It is where users review:

- available balance
- held earnings
- pending review state
- paid totals
- current reward model
- payout method status
- payout readiness
- active promotions and bonus history
- recent cleared-performance trends
- payout history

## How the dashboard is organized

The page now separates money state from analytics.

Expect to see:

- a top summary area
- a "What happens next" timeline
- payout status
- a payout readiness checklist
- earnings breakdown
- performance detail
- held/review guidance
- active promotions
- referral and support context
- payout history
- bonus history

This makes it easier to answer "can I request payout yet?" before digging into deeper reports.

## Core reward models

fyuhls supports:

- `PPD` for qualifying downloads
- `PPS` for attributed premium sales
- `Hybrid` for mixed download and premium earnings

Referral commissions are separate from the model itself and may be enabled on top of it.

## Held, pending, cleared, and paid

These states are worth learning because users ask about them often.

### Pending review

This means activity is still being evaluated by the current fraud and qualification rules.

### Held

This means earnings were recognized but are still waiting for the configured hold window or review logic to finish.

### Cleared

This means the balance is eligible to be requested for payout, subject to payout thresholds and payout details.

### Paid

This means the payout was processed and moved into completed history.

## Payout requests

Before a user can request payout cleanly, they should have:

- a cleared balance
- a currently supported saved payout method
- saved payout details in Settings
- no payout already pending or approved

The payout request workflow now uses the saved payout destination from the account settings instead of trusting a one-off override in the request modal.

Current security posture also matters here:

- changing payout details requires the current password
- requesting payout requires the current password
- those step-up checks are rate-limited

If a payout request looks incomplete, check:

- the user's Settings page
- the selected payout method
- whether rewards are enabled for that account and package

## Referral earnings

If referrals are enabled:

- referred-user earnings can contribute to the same broader rewards picture
- referral commissions may also have hold behavior
- referral activity should be read as earning activity, not just signup count

Use the dashboard to understand whether the user is earning through:

- downloads
- premium sales
- referrals
- or a mix of those

## Operational reality for admins

If balances are not clearing or totals look stale, do not start with the frontend.

Check:

- Monetization settings in Config Hub
- cron freshness
- rewards fraud and qualification rules
- payout thresholds

If a large balance cleared suddenly, review the hold timing before approving a payout blindly.

## Common support questions

### "Why is my balance lower than expected?"

Check:

- pending review state
- held earnings
- rejected or filtered traffic
- whether a bonus offer is still pending review instead of already credited
- whether the user is on the model they think they are on

### "Why can I not request payout?"

Check:

- cleared balance
- payout minimum
- whether the saved payout method is still enabled by the site
- saved payout details
- whether another payout request is already pending

### "Why did this payout not go through?"

Check:

- payout history status
- stored payout details
- whether the request is pending, approved, paid, or rejected

## Related pages

- [Bonus Offers](Bonus-Offers)
- [Creator Rewards](Creator-Rewards)
- [Rewards Fraud](Rewards-Fraud)
- [Config Hub Reference](Config-Hub-Reference)
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
