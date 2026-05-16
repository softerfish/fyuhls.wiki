# Email and SMTP

Use this page for outbound email setup and troubleshooting.

It is the operator bridge between public account flows and reliable delivery. If email is unhealthy, users feel it in verification, password reset, support, and some rewards or promotion notifications.

## In fyuhls

Config Hub > Email handles:

- SMTP host
- SMTP port
- encryption mode
- auth username and password
- sender address
- rate limit
- queue visibility
- test connection
- test email
- built-in email templates

The page also shows quick queue stats such as:

- pending in queue
- sent in the last 24 hours
- failed attempts

## Current operating notes

- SMTP host validation is intentionally strict
- unsafe private or loopback targets are rejected
- SMTP issues should be worked from the Email page and System Status, not from support tools

## Best practice

- save the SMTP form
- test connection
- send a test email
- review the queue counters if mail still feels delayed
- then test one real password-reset or verification flow

## If delivery fails

Check:

- host
- port
- auth mode
- secure method
- sender address
- queue health
- recent logs in System Status
- whether the `mail_queue` cron task is running every minute

## Template editing

System templates are edited on the same page.

Use them for:

- account confirmation and password reset mail
- package and storage warnings
- security alerts
- withdrawal status updates
- bonus-offer promotion and credit events
- contact and DMCA responders
- admin notification messages

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Tickets](Tickets)
- [Bonus Offers](Bonus-Offers)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
