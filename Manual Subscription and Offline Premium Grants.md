# Manual Subscription and Offline Premium Grants

Use this page when you need to grant or repair premium access without starting a Stripe or PayPal checkout.

This is an exception and repair workflow, not the normal billing path.

## When to use it

Use it for:

- support recovery
- offline payments
- migration cleanup
- entitlement repair
- one-time administrative grants with a clear reason

Do not use it when the real goal is:

- normal paid checkout
- testing coupon-aware checkout
- starting recurring billing
- stacking extra premium time onto an already-live subscription without checking overlap rules

## What the action does

It:

- creates a one-time admin-created premium record
- updates the user package and premium expiry when the record is active
- adds an operator note to the audit trail

It does not:

- create a Stripe or PayPal charge
- create auto-renew
- simulate coupon logic

## Good workflow

1. Confirm the account in [Users](Users).
2. Confirm normal checkout is not the right tool.
3. Choose the package and term deliberately.
4. Write a note that explains why the manual path was used.
5. Verify the resulting account access and expiry after saving.

## When not to use it

Avoid this page if:

- the user can still complete normal checkout
- you need a discount workflow rather than a manual grant
- you are trying to repair a provider callback without first confirming the payment story

In those cases use:

- [Subscriptions](Subscriptions)
- [Coupons](Coupons)
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)

## Support and audit expectations

Manual premium changes should always leave a clean paper trail:

- who requested it
- why checkout was bypassed
- what term or package was granted
- whether the grant was compensation, migration cleanup, or offline payment handling

If your team reviews staff actions later, this note matters.

## Related pages

- [Subscriptions](Subscriptions)
- [Users](Users)
- [Coupons](Coupons)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
