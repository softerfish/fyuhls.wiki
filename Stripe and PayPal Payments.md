# Stripe and PayPal Payments

fyuhls supports paid package checkout through Stripe and PayPal. Both gateways are configured from:

- **Admin -> Config Hub -> Monetization**

Coupons also now interact directly with premium checkout, so payment testing should include both discounted and non-discounted cases when you plan to run promotions.

Use these step-by-step pages for the actual setup:

- [Stripe Checkout Setup](Stripe-Checkout-Setup)
- [Stripe Test Mode Setup](Stripe-Test-Mode-Setup)
- [PayPal Checkout Setup](PayPal-Checkout-Setup)
- [PayPal Sandbox Setup](PayPal-Sandbox-Setup)

## Important readiness rule

A gateway is only considered ready when:

1. the gateway is enabled in Config Hub, and
2. the required credentials are saved

Examples:

- Turning on **Enable PayPal Checkout** without a **Client ID** and **Client Secret** does **not** make PayPal usable.
- Turning on **Enable Stripe Checkout** without a **Secret Key** does **not** make Stripe usable.

If a gateway is enabled but not fully configured, checkout will treat it as unavailable.

## What package payments affect

Package payments affect more than just package activation.

Depending on your monetization settings, one completed premium purchase can also affect:

- the buyer subscription state
- coupon redemption history
- uploader PPS earnings
- referral earnings tied to that PPS earning

That is why refund and denial testing matters. A payment test is not complete until you understand how later gateway-state changes affect the rewards side too.

## Current payment behavior

The current payment flow supports:

- pending transaction creation before redirecting to the gateway
- coupon-aware checkout previews and reservation handling
- zero-dollar coupon checkout completion without forcing a gateway
- Stripe Checkout redirect and success confirmation
- PayPal server-side order creation, approval redirect, and capture
- callback and transaction-state handling that can move a completed transaction into `refunded` or `denied` later
- PPS and related referral reversals when payment state changes require them

## Current coupon limitations

Discounted checkout is supported, but recurring coupon behavior differs by gateway.

### Stripe

Stripe is the better fit when you want:

- recurring premium subscriptions
- recurring discounted subscription campaigns
- more flexible introductory recurring offers

### PayPal

PayPal is the safer choice when you want:

- standard one-time package purchases
- one-time discounted premium terms

Current caution:

- recurring PayPal coupon discounts are not the preferred path
- if auto-renew plus discount is important, prefer Stripe

## What to test before going live

Minimum gateway test plan:

- one successful normal checkout
- one cancelled checkout
- one discounted checkout if coupons are enabled
- one refund or denial path if rewards or affiliate effects matter
- one recurring path if you plan to offer auto-renew

If you use coupons on recurring Stripe plans, also test whether the campaign's duration and billing term behave the way staff expect.

## Best practice

- test in sandbox first
- validate one successful payment end-to-end
- validate one cancelled checkout path
- if rewards are enabled, validate at least one refunded or denied path too
- only then move live package traffic onto the gateway

## Fast path for testing

If you are still wiring things up and just want the test credentials and webhook steps:

- use [Stripe Test Mode Setup](Stripe-Test-Mode-Setup) for Stripe
- use [PayPal Sandbox Setup](PayPal-Sandbox-Setup) for PayPal

## Related pages

- [Coupons](Coupons)
- [Packages](Packages)
- [Rewards and Withdrawals](Rewards-and-Withdrawals)
