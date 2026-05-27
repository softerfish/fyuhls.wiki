# Config Hub Guide

Config Hub is the main operator control surface for fyuhls. Use it when you need to change site-wide behavior without editing code or theme files.

This page is the task-oriented companion to [Config Hub Reference](Config-Hub-Reference). The reference tells you what exists. This guide helps you decide where to go and what to verify after a change.

## When to use Config Hub

Use Config Hub when you are changing:

- site-wide defaults
- security posture
- email delivery behavior
- storage or delivery behavior
- rewards and payment master settings
- cron-driven automation behavior
- SEO or crawler-facing behavior

Use another admin page instead when you are working on:

- one user
- one package
- one ticket
- one file
- one storage node migration
- one public content page

## Good operator workflow

1. Change one tab at a time.
2. Save that tab only.
3. Test the matching real workflow right away.
4. Check [System Status and Diagnostics](System-Status-and-Diagnostics) if the change affects storage, downloads, rewards, cron, or email.
5. Check [Staff Permissions and Activity](Staff-Permissions-and-Activity) when the change is security-sensitive or affects money, access, or moderation.

## What each tab is for

### General

Use General for the install baseline:

- site name and branding defaults
- registration behavior
- maintenance mode
- email verification policy
- reserved usernames
- footer branding
- FFmpeg and thumbnail-related basics
- demo mode

Good habit:

- keep General for broad install behavior
- move to Uploads, Downloads, Tickets, or Monetization when the setting is really specific to that area

### Security

Use Security for identity protection and infrastructure trust:

- ProxyCheck mode and scope
- VPN and proxy policy
- whitelist entries
- login and registration rate limits
- 2FA policy
- captcha and Turnstile placement
- Cloudflare trust
- local reverse-proxy trust
- encryption maintenance
- schema health visibility

Related guide: [Security Operations](Security-Operations)

### Email

Use Email for:

- SMTP host, port, and auth
- sender details
- send-test actions
- system templates
- ticket and support notifications

If users are not receiving receipts, resets, or support replies, check Email before editing account or subscription records.

### Storage

Use Storage for:

- storage-node inventory
- default and read-only status
- migration entry points
- provider-specific setup helpers
- CORS reminders for direct browser uploads

Detailed node work lives in [Storage Nodes](Storage-Nodes).

### Monetization

Use Monetization for:

- creator rewards enablement
- referral behavior
- PPS and PPD model settings
- payout methods
- anti-abuse rules
- Stripe and PayPal master settings
- bonus offers and promotions

If payout timing, bonus review behavior, or rewards visibility looks wrong, check Monetization before assuming the frontend is stale.

### SEO

Use SEO for:

- canonical base URL
- homepage metadata
- sitemap behavior
- robots behavior
- verification tags
- custom head code

SEO shapes search-facing behavior. [Site Content Editor](Site-Content-Editor) shapes public copy.

### Cron

Use Cron for:

- heartbeat visibility
- task intervals
- last-run visibility
- manual task execution

If a task shows `Never`, confirm the deployed cron command, code path, and feature prerequisites before assuming the task itself is broken.

### Downloads

Use Downloads for:

- account-required downloads
- country blocks
- active-download tracking
- remote URL background processing
- CDN redirect behavior
- delivery handoff choices
- streaming and completion-log behavior

Related guides:

- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Live Downloads](Live-Downloads)

### Uploads

Use Uploads for:

- allowed extensions
- concurrent upload behavior
- duplicate detection
- guest upload rules
- original filename in URL behavior
- replace-file-in-place behavior
- browser-upload UX defaults

Operator reminders:

- dedup still creates a separate file record for the uploader
- dedup still counts against uploader quota
- replace-file-in-place is safest on tightly controlled installs

### Link Checker

Use Link Checker for:

- enabling or disabling the public checker
- max links per check
- per-IP rate limits
- whether checker results can be copied into an account

Always test the real guest flow after changing this area.

### Tickets

Use Tickets for:

- support inbox behavior
- staff-reply notifications
- close notifications
- waiting-on-user reminders
- support ticket rate limits
- contact, abuse, and DMCA intake rate limits

This tab shapes both the user-facing ticket area and the admin-side shared queue.

## Common task map

- I need to harden login, VPN, or captcha behavior: use Security
- I need to fix receipt or reset emails: use Email
- I need to change default upload or download behavior: use Uploads or Downloads
- I need to repair rewards or payment master switches: use Monetization
- I need to fix stuck automation or scheduled jobs: use Cron
- I need to change crawler-facing metadata: use SEO

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Security Operations](Security-Operations)
- [Subscriptions](Subscriptions)
- [Manual Subscription and Offline Premium Grants](Manual-Subscription-and-Offline-Premium-Grants)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
