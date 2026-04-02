# email and smtp guide

fyuhls uses SMTP and an internal queue for account, security, rewards, payout, and payment emails.

## basic smtp setup

1. Open `Admin > Config Hub > Email`.
2. Enter the SMTP host.
3. Enter the SMTP port.
4. Set the sender name and from address.
5. Choose the correct encryption mode.
6. Turn on authentication if your provider requires it.
7. Enter the SMTP username and password.
8. Save.

## test sequence

Always test in this order:

1. save the settings
2. click `Test Connection`
3. click `Send Test Email`
4. confirm the message lands in a real inbox

## queue behavior

fyuhls uses a queue-aware model for outgoing mail.

That means:

- a save or trigger may only enqueue the message first
- cron must run so queued mail continues to send
- SMTP can be configured correctly and still feel broken if cron is not running

## templates

Templates are grouped into categories such as:

- Account
- Security
- Rewards
- Payments

When editing templates:

1. keep the message short and clear
2. preserve any variables the template expects
3. verify links still point to the right site URL
4. send a test if the template is important

## troubleshooting

### test connection fails

Check:

1. SMTP host
2. port
3. encryption mode
4. username and password
5. firewall or outbound port restrictions

### connection works but mail never arrives

Check:

1. spam folder
2. sender reputation
3. SPF, DKIM, and DMARC
4. queue and cron health

## launch checklist

1. configure SMTP
2. test connection
3. send a test email
4. verify password-reset mail
5. verify account-verification mail
6. confirm cron is processing the queue
