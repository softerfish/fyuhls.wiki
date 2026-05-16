# Bonus Offers

Bonus Offers are the promotions system inside fyuhls.

Use them when you want to run campaigns on top of the normal rewards program without building a separate wallet or payout workflow.

## What Bonus Offers can do

Bonus Offers can be used for:

- milestone campaigns
- limited-time promotions
- referral-style promotions
- weekday- or schedule-based campaigns
- public promotions visible on `/promotions`
- account-only campaigns visible on the rewards dashboard

Recent versions turned Bonus Offers into a first-class monetization workflow rather than a one-off promo preset.

## Where admins manage them

The main operator surface is:

- **Config Hub > Monetization > Bonus Offers**

That area now supports:

- creating and editing offers
- start and end scheduling
- timezone-aware windows
- weekday windows
- audience targeting
- public visibility
- auto-credit vs pending-review behavior
- review of pending bonus awards

## Where users see them

Users can see Bonus Offers in two main places:

- `/promotions` for the broader campaign page
- `/rewards` for progress, bonus totals, and bonus history

That means promotions are no longer hidden away as an admin-only idea. Users can see:

- what is active
- what threshold matters
- how far along they are
- whether the bonus will auto-credit or wait for approval

## How award flow works

Bonus money is not a separate withdrawal system.

The flow is:

1. the user qualifies for an offer
2. the offer either auto-credits or lands in pending review
3. approved or auto-credited bonuses write into the rewards ledger as `bonus`
4. credited value joins the same broader rewards balance users later withdraw from

This is why Bonus Offers should be read together with:

- [Creator Rewards](Creator-Rewards)
- [Rewards and Withdrawals](Rewards-and-Withdrawals)

## Auto-credit vs pending review

This is one of the most important operator choices.

### Auto-credit

Use this when the campaign rule is low-risk and easy to trust automatically.

Examples:

- simple milestone behavior
- tightly controlled campaigns
- promotions where support volume would be worse than the small fraud risk

### Pending review

Use this when the offer is easier to game or needs operator judgment.

Examples:

- higher-value campaigns
- promotions tied to suspicious traffic patterns
- campaigns where manual approval is part of the business process

## Public visibility

Offers can be public or more narrowly targeted.

Public visibility controls whether a user can discover the offer from the public or account-side promotions surface. This is separate from whether the rule is actually eligible for that user.

## Notifications and email

Bonus Offers can trigger both in-app visibility and email communication.

Current template support includes:

- offer started
- earned and pending review
- credited
- reversed

That messaging is managed through the normal Email Templates area rather than hardcoded strings.

## Review and support habits

When users say a promotion is missing or did not credit, check:

- whether the offer is active
- whether the user matches the audience
- whether the threshold was really reached
- whether the offer is auto-credit or pending review
- whether the bonus history on `/rewards` shows it as pending, credited, rejected, or reversed

If a campaign is producing unusual balances quickly, review it alongside [Rewards Fraud](Rewards-Fraud) before approving withdrawals blindly.

## Related pages

- [Creator Rewards](Creator-Rewards)
- [Rewards and Withdrawals](Rewards-and-Withdrawals)
- [Rewards Fraud](Rewards-Fraud)
- [Config Hub Reference](Config-Hub-Reference)
