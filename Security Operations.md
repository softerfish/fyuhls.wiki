# Security Operations

Security Operations is the operator guide for identity protection, bot protection, infrastructure trust, and sensitive maintenance work in fyuhls.

Use it together with [Config Hub Guide](Config-Hub-Guide) and [Config Hub Reference](Config-Hub-Reference).

## What belongs here

Use the Security area for:

- ProxyCheck mode and scope
- VPN and proxy policy
- login and registration rate limits
- 2FA policy
- captcha and Turnstile placement
- Cloudflare trust
- local reverse-proxy trust
- encryption maintenance
- schema-health and drift repair visibility

Use other pages for:

- abuse or DMCA processing
- reward-fraud review
- package UX rules
- user-specific moderation actions

## ProxyCheck and enforcement model

The main protection modes are:

- `None`: do not query ProxyCheck and do not block on it
- `Enforcement`: block suspicious traffic
- `Intelligence`: collect the signal for review and scoring without blocking by itself

Enforcement scope matters too:

- all public pages
- download pages only

Download-only enforcement can be the safer choice when you want the marketing site and account area to stay reachable while still protecting transfer surfaces.

## 2FA policy

Use 2FA settings to:

- enable 2FA globally
- set an enforcement date when you are ready
- harden sensitive account actions

Rollouts go better when you:

1. announce the policy first
2. verify email and support flows are healthy
3. avoid forcing a deadline until the support team is ready

## Captcha and bot protection

Use captcha and Turnstile for:

- login
- registration
- public forms
- download-adjacent surfaces

After any captcha change, test the real public flow instead of assuming the keys or placements are correct.

## Cloudflare and trusted proxies

Only trust Cloudflare headers if:

- the site is actually behind Cloudflare
- the trusted ranges are current
- you have verified the real client IP path end to end

Use local reverse-proxy trust only when your deployment actually needs it.

Bad trust settings are worse than no trust settings, because they can make spoofed headers look authoritative.

## Encryption and schema maintenance

Treat encryption-key and migration actions as maintenance-window work.

Do not rotate or replace the live encryption key casually. Confirm you understand the impact on existing stored data before making changes.

Schema-health and repair tools are operational tools, not routine daily buttons.

## Security change checklist

After changing Security settings, verify:

- the reported client IP is still correct
- login and registration still work
- downloads behave as intended under the new enforcement scope
- support and public forms still behave as intended
- related queues and diagnostics stay healthy

## Related pages

- [Config Hub Guide](Config-Hub-Guide)
- [Cloudflare Setup](Cloudflare-Setup)
- [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
- [ProxyCheck Setup](ProxyCheck-Setup)
- [Two-Factor Auth](Two-Factor-Auth)
- [Rewards Fraud](Rewards-Fraud)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
