# Config Hub Reference

Config Hub is the main settings surface for fyuhls. It is where you shape how the site behaves without touching code or theme overrides.

Current tabs:

- General
- Security
- Email
- Storage
- Monetization
- SEO
- Cron
- Downloads
- Uploads
- Link Checker
- Tickets

## How to use Config Hub well

- save one area at a time
- test the matching user flow right after the save
- if the setting touches storage, downloads, rewards, or email, check **System Status** after the change
- if a setting changes queue behavior or automation, also check **Cron and Heartbeat**

## General

Use this for:

- site name
- registration behavior
- maintenance mode
- email verification requirements
- reserved usernames
- footer branding
- FFmpeg path and enablement
- demo mode

Good operator habit:

- treat General as the public-site baseline, not a dump for one-off fixes
- if a behavior feels specific to uploads, downloads, or rewards, change it in the matching tab instead

## Security

Use this for:

- encryption notices and migration visibility
- VPN and proxy handling
- Cloudflare trust behavior
- local reverse-proxy trust behavior
- Turnstile and captcha placements
- rate limits
- two-factor authentication policy
- database drift and schema health visibility
- sensitive-action step-up protection behavior

Current structure to remember:

- **Identity & VPN** holds protection mode, ProxyCheck key, whitelist, and login or registration rate limits
- **Two-Factor Authentication** is saved separately inside the Security area
- **Captcha** stores Turnstile keys and placements
- **Cloudflare** handles trusted-header behavior and IP-range sync
- **Local Reverse Proxy Headers** is the safer way to trust loopback or same-host proxy forwarding when you actually use it
- **Migration** and **Database Health** are action areas, not normal settings forms

Protection Mode now has three clear states:

- **None**: do not query ProxyCheck and do not block VPN or proxy traffic
- **Enforcement**: block suspicious VPN or proxy traffic before it reaches normal app flows
- **Intelligence**: query ProxyCheck and store the result for fraud scoring without blocking by itself

VPN/proxy scope matters too:

- you can apply enforcement across all public pages
- or only on download pages if that better fits your site

Practical security habit:

- leave Cloudflare and local proxy trust off unless your deployment really uses them
- test the real visitor IP in logs or diagnostics after any proxy-trust change
- treat two-factor throttles and sensitive-action password checks as part of the same broader account-hardening story

## Email

Use this for:

- SMTP host, port, auth, and encryption mode
- sender address
- send-test actions
- system email templates
- support and ticket notification behavior

Current operator reality:

- SMTP host and port are validated more strictly than older releases
- the admin Email tab includes both transport setup and editable system templates
- ticket events, email-change confirmation, password resets, and transactional flows all depend on this area being healthy

## Storage

Use this for:

- server inventory
- active and read-only status
- migration entry points
- provider-specific setup notes
- browser-upload CORS reminders for object storage

Detailed storage operations still live in [Storage Nodes](Storage-Nodes).

## Monetization

Use this for:

- creator rewards enablement
- referral enablement
- bonus offers and promotions
- PPD and PPS model settings
- hybrid behavior
- payout methods
- anti-abuse rules
- Stripe and PayPal settings

Important practical point:

- if Creator Rewards screens look wrong, check Monetization before assuming the frontend is wrong
- if payout timing feels wrong, check both Monetization and Cron
- if active promotions, bonus awards, or bonus review state look wrong, check the Bonus Offers pane here before assuming the rewards dashboard is stale

Bonus Offers now live as a first-class monetization workflow. Use them for:

- milestone promotions
- limited-time campaigns
- referral-style campaigns
- weekday- or timezone-aware offers
- auto-credit vs pending-review bonus behavior
- public promotion visibility and announcement controls

## SEO

Use this for:

- canonical base URL
- homepage metadata
- sitemap output
- robots behavior
- verification tags
- custom head code

This area now sits next to the public Site Content flow rather than replacing it:

- **SEO** shapes search-facing metadata
- **Site Content** shapes public copy and messaging

## Cron

Use this for:

- heartbeat visibility
- task intervals
- last-run timestamps
- manual task execution

If a task shows `Never`, check:

- whether the cron command path is correct
- whether the deployed code path matches the live install
- whether the task is gated by a feature that is actually enabled

## Downloads

Use this for:

- account-required downloads
- country download blocks
- active download tracking
- remote URL background processing
- CDN redirect behavior
- Nginx completion log path
- stream support
- delivery choices that affect whether Fyuhls stays involved longer during downloads

This is also where the operator-facing rules behind the shared download-state pages live, including:

- blocked or unavailable page behavior
- VPN/proxy enforcement effects
- link-generation and delivery behavior
- guest, free-user, and premium download rules

## Uploads

Use this for:

- allowed extensions
- concurrent upload behavior
- duplicate detection
- guest upload rules
- original filename in URL behavior
- replace-file-in-place behavior
- browser upload presentation options

Deduplication still deserves operator attention:

- it reuses an existing stored object when the uploaded file hash already exists
- it still creates a separate file record for the uploader
- it still counts against that uploader's quota

Replace File In Place deserves operator judgment too:

- it is mainly recommended for single-uploader or tightly controlled installs
- on open multi-uploader sites, a trusted public URL can keep the same link while the underlying file is changed later

## Link Checker

Use this for:

- enabling or disabling the public footer link checker
- setting the maximum links per check
- setting the rate limit per IP
- allowing or disallowing **Copy To Account** from checker results

This area controls a public tool, so test the real guest flow after changes.

## Tickets

Use this for:

- support inbox behavior
- staff-reply notifications
- close notifications
- waiting-on-user reminders
- rate limits for support tickets
- public request rate limits for Contact, Abuse, and DMCA

This tab controls the behavior around both:

- the user-facing **Tickets** area
- the admin-side shared queue in **Requests**

## Related pages

- [Bonus Offers](Bonus-Offers)
- [Scaling Guide](Scaling-Guide)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
- [Tickets](Tickets)
- [Site Content Editor](Site-Content-Editor)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Requests and Compliance](Requests-and-Compliance)
