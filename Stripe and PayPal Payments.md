# Stripe and PayPal Payments

fyuhls supports package checkout and payment gateway configuration from Config Hub.

## Stripe

Set:

- publishable key
- secret key
- webhook secret

## PayPal

Set:

- client ID
- client secret
- webhook ID
- sandbox toggle

## Recent notes

- callback and transaction handling are tighter and less trusting
- payment transitions are safer than older loose state-change behavior
- completed transactions can now still move into `refunded` or `denied` when the gateway later reports that state
- premium-sale earnings and any related referral earnings should follow those later gateway transitions instead of staying cleared forever

## Monetization interaction

Package payments affect more than just package activation.

Depending on your monetization settings, one completed premium purchase can touch:

- the buyer subscription state
- the uploader PPS earning
- any downstream referral earning based on that uploader earning

That is why refund and denial testing matters. A payment gateway test is not complete until you understand how later transaction-state changes affect the earnings side too.

## Best practice

- test sandbox first
- validate one completed payment end-to-end
- validate one refunded or denied payment path too if you use monetization
- only then move live package traffic onto the gateway
