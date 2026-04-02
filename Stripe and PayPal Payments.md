# stripe and paypal payments guide

fyuhls supports paid package checkout through Stripe and PayPal.

## before you configure payments

Make sure:

1. packages and prices are ready enough to test
2. SMTP works if you want payment emails
3. the site URL is correct
4. cron is healthy

## stripe setup

1. Open `Admin > Config Hub > Monetization`.
2. Enable `Stripe Checkout`.
3. Enter the Stripe secret key.
4. Enter the Stripe webhook secret.
5. Save.
6. Configure the Stripe webhook callback.
7. Run a test purchase before going live.

## paypal setup

1. Enable `PayPal Checkout`.
2. Enter the PayPal client ID.
3. Enter the PayPal client secret.
4. Enter the PayPal webhook ID.
5. Leave sandbox mode on until testing is complete.
6. Save.
7. Configure the webhook and return flow on the PayPal side.
8. Run a sandbox purchase before going live.

## what happens on success

1. fyuhls records the transaction
2. the user's package is upgraded
3. expiry or premium status is updated
4. payment emails can be sent if enabled

## test checklist

1. test one Stripe purchase
2. test one PayPal purchase
3. confirm the package changes correctly
4. confirm the transaction status is correct
5. confirm the related emails look right
