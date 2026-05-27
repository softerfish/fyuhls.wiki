# Subscriptions

Subscriptions is the billing-history and entitlement review page for premium upgrades. Use it to confirm who paid, how they paid, what package they received, and when premium access should expire.

## What this page is for

Use Subscriptions when you need to:

- review premium billing history
- confirm the package granted by checkout
- check expiry timing
- verify the payment source
- investigate a user who says they paid but still look free

Use [Manual Subscription and Offline Premium Grants](Manual-Subscription-and-Offline-Premium-Grants) instead when you need to create a one-time admin-side premium record.

## How to review a subscription

1. Start with the newest payment or the reported user.
2. Check the package and expiry date.
3. Verify the payment method.
4. Cross-check the user account if the billing row looks right but access still looks wrong.

Related page: [Users](Users)

## What to verify

### Package and entitlement

Confirm that:

- the granted package matches what was purchased
- premium expiry lines up with the expected term
- the user record reflects the same access story

### Payment source

Check whether the subscription came from:

- Stripe
- PayPal
- rewards balance
- manual support repair
- another supported checkout path

The source tells you where to look next if something broke.

### Renewal and expiry

Keep these realities in mind:

- expiry-warning emails depend on both Email and Cron being healthy
- once premium expires, the user falls back through the normal package path
- manual grants do not create auto-renewing billing

## Common support cases

### User paid but still looks free

Check in this order:

1. the subscription or payment row exists
2. the package and expiry are correct
3. the user account reflects the granted access
4. provider callbacks and email are healthy if the record is missing

### Refund or chargeback happened

Handle the provider-side money movement first, then bring the app-side package and expiry story back in line.

### Customer did not get a receipt

If the payment looks correct here, investigate email delivery before editing subscription records.

## What this page does not do

- it does not create a new gateway charge
- it does not start recurring billing by itself
- it does not replace package management
- it does not replace user moderation or support notes

## Related pages

- [Manual Subscription and Offline Premium Grants](Manual-Subscription-and-Offline-Premium-Grants)
- [Users](Users)
- [Packages](Packages)
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
- [Email and SMTP](Email-and-SMTP)
