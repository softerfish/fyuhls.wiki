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

## v0.1.2 notes

- callback and transaction handling are tighter and less trusting
- payment transitions are safer than older loose state-change behavior

## Best practice

- test sandbox first
- validate one completed payment end-to-end
- only then move live package traffic onto the gateway
