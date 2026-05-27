# Coupons

Coupons let you run premium-package discount campaigns without relying on manual staff exceptions at checkout.

Use them when you need:

- public promo codes
- retention or renewal offers
- new-customer introductory discounts
- one-time support recovery codes
- recurring discount windows on eligible subscriptions

## Where coupons live

Coupons are managed from:

- **Admin -> Coupons**

They work with the premium checkout flow and interact with:

- packages
- package billing options
- subscriptions
- Stripe and PayPal checkout
- transaction history

## What a coupon can control

Each coupon can define:

- the public code the buyer enters
- an internal campaign label for staff
- whether the coupon is active
- start and end dates
- fixed-amount or percent discounts
- an optional dollar cap for percent discounts
- whether it applies to all paid packages or only selected ones
- whether it applies to all billing options or only selected ones
- whether it is for new paid signups, renewals, or both
- whether renewal eligibility is strict to active subscribers or also allows returning former premium users
- one-time, first-few-cycles, or recurring discount duration
- total redemption limits
- per-user redemption limits

## How checkout behaves

The checkout flow now treats coupons as a first-class part of the transaction:

1. the buyer enters a code
2. fyuhls previews the discount against the selected package and billing option
3. checkout reserves coupon capacity before sending the buyer to the gateway
4. the reservation is finalized or released based on the real checkout outcome

This matters because limits are enforced honestly even when multiple buyers are checking out at the same time.

## Zero-dollar and discounted checkout

Important behavior:

- coupons can never push the price below `0.00`
- if the final amount reaches `0.00`, fyuhls completes the checkout without forcing Stripe or PayPal
- normal paid discounted checkouts still go through the selected gateway

That makes coupons useful for:

- full first-cycle promo campaigns
- support apology credits
- limited free-upgrade offers

## Gateway notes

Stripe and PayPal do not behave identically once recurring discounts are involved.

### Stripe

Stripe supports recurring coupon-aware checkout, including recurring discount windows, but the coupon still has to map cleanly to the billing term.

Examples of cases that need extra care:

- repeated renewal discounts that do not map cleanly to monthly or yearly recurring terms
- percent coupons that also use a dollar cap for multi-cycle recurring offers

### PayPal

PayPal supports discounted one-time package purchases, but recurring coupon discounts are more limited.

Current rule:

- recurring PayPal coupon discounts are not considered a safe path
- if you want recurring discounted auto-renew, prefer Stripe
- if you want PayPal with a discount, use a one-time discounted term instead of recurring auto-renew

## How eligibility works

Coupon eligibility is evaluated at checkout time, not just when the coupon is created.

That means fyuhls checks:

- whether the coupon is active yet
- whether it has already expired
- whether the selected package is allowed
- whether the selected billing option is allowed
- whether the buyer qualifies as a new paid customer, renewal customer, or both
- whether the coupon has remaining total capacity
- whether the user still has remaining per-user allowance

Staff accounts with coupon or subscription management power should not redeem staff-created coupons on themselves.

## What changing a coupon does

Changing a coupon affects future checkout starts immediately.

Examples:

- disabling a coupon stops new checkouts from starting with it
- changing package targeting changes which plans accept it next
- changing limits changes the remaining capacity calculation
- changing discount rules changes the next preview and checkout amount

Fyuhls also invalidates older pending coupon reservations when staff materially change the coupon's activity, timing, limits, eligibility, or discount behavior.

That helps prevent stale browser sessions from redeeming an out-of-date offer.

## Operational habits

Good habits for coupon management:

- give each coupon a clear internal label
- decide whether the campaign is for acquisition, retention, or support before you build it
- test one real preview on each targeted package and billing option
- test one success path and one cancel path before going public
- prefer short expiration windows for high-value offers
- review recent redemptions on the coupon detail page before extending or cloning an older campaign

## Package and billing dependency notes

Coupons depend on the packages and billing options they target.

Important side effect:

- package deletion should fail closed if a coupon still depends on that package or one of its billing options

If staff cannot delete a package, check coupons before assuming the package editor is stuck.

## Related pages

- [Packages](Packages)
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
- [Stripe Checkout Setup](Stripe-Checkout-Setup)
- [PayPal Checkout Setup](PayPal-Checkout-Setup)
- [Users](Users)
