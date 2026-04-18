# Email and SMTP

Use this page for outbound email setup and troubleshooting.

## In fyuhls

Config Hub > Email handles:

- SMTP host
- SMTP port
- encryption mode
- auth username and password
- sender address
- rate limit
- test connection
- test email

## v0.1.2 notes

- SMTP host validation is stricter
- unsafe private or loopback targets are rejected
- you should use the email config page for SMTP issues, not the support page

## Best practice

- save the SMTP form
- test connection
- send a test email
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
