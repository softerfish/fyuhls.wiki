# fyuhls wiki

This wiki is the operator handbook for fyuhls `v0.1.5`.

Use it when you need:

- deployment guidance
- admin-side configuration notes
- storage and delivery setup help
- monetization and rewards operations
- API and extension references

## Recommended reading order

1. [Installation and Deployment](Installation-and-Deployment)
2. [Config Hub Reference](Config-Hub-Reference)
3. [Storage Nodes](Storage-Nodes)
4. [Local Storage](Local-Storage)
5. [Wasabi Setup](Wasabi-Setup)
6. [Cloudflare R2 Setup](Cloudflare-R2-Setup)
7. [Backblaze B2 Setup](Backblaze-B2-Setup)
8. [S3 Compatible Setup](S3-Compatible-Setup)
9. [Uploads and Downloads](Uploads-and-Downloads)
10. [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
11. [File Manager Guide](File-Manager-Guide)
12. [Admin Dashboard Guide](Admin-Dashboard-Guide)
13. [Cron and Heartbeat](Cron-and-Heartbeat)
14. [System Status and Diagnostics](System-Status-and-Diagnostics)
15. [Support Center and Support Bundles](Support-Center-and-Support-Bundles)
16. [Email and SMTP](Email-and-SMTP)
17. [Packages](Packages)
18. [Nginx Setup](Nginx-Setup)
19. [Cloudflare Setup](Cloudflare-Setup)
20. [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
21. [ProxyCheck Setup](ProxyCheck-Setup)
22. [Rewards and Withdrawals](Rewards-and-Withdrawals)
23. [Rewards Fraud](Rewards-Fraud)
24. [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
25. [Requests and Compliance](Requests-and-Compliance)
26. [Two-Factor Auth](Two-Factor-Auth)
27. [Public API](Public-API)
28. [Plugin Development](Plugin-Development)
29. [Theme Overrides and Branding](Theme-Overrides-and-Branding)
30. [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin)

## What changed in v0.1.5

- account-facing pages such as the file manager, settings, rewards, and affiliate views now share a more consistent shell and sidebar structure
- human-facing download-state pages now use a shared rendering path, which makes ad placement and blocked-state behavior more consistent
- VPN and proxy protection now supports three clear modes: `None`, `Enforcement`, and `Intelligence`
- the Requests inbox now includes in-place DMCA file-removal processing with live activity updates
- Rewards Fraud now has stronger proxy/VPN intelligence guidance and a clearer manual review flow
- storage, cron, and admin workflow pages are more internally consistent with the current admin surface

## Page map

### Core setup

- [Installation and Deployment](Installation-and-Deployment)
- [Config Hub Reference](Config-Hub-Reference)
- [Admin Dashboard Guide](Admin-Dashboard-Guide)
- [Cron and Heartbeat](Cron-and-Heartbeat)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Support Center and Support Bundles](Support-Center-and-Support-Bundles)

### Storage and delivery

- [Storage Nodes](Storage-Nodes)
- [Local Storage](Local-Storage)
- [Wasabi Setup](Wasabi-Setup)
- [Cloudflare R2 Setup](Cloudflare-R2-Setup)
- [Backblaze B2 Setup](Backblaze-B2-Setup)
- [S3 Compatible Setup](S3-Compatible-Setup)
- [Nginx Setup](Nginx-Setup)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [File Manager Guide](File-Manager-Guide)

### Accounts and protection

- [Packages](Packages)
- [Two-Factor Auth](Two-Factor-Auth)
- [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin)
- [Cloudflare Setup](Cloudflare-Setup)
- [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
- [ProxyCheck Setup](ProxyCheck-Setup)

### Monetization and compliance

- [Rewards and Withdrawals](Rewards-and-Withdrawals)
- [Rewards Fraud](Rewards-Fraud)
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
- [Requests and Compliance](Requests-and-Compliance)

### Integrations and extensions

- [Email and SMTP](Email-and-SMTP)
- [Public API](Public-API)
- [Plugin Development](Plugin-Development)
- [Theme Overrides and Branding](Theme-Overrides-and-Branding)

## Maintenance rule

When a product behavior changes, update these together:

1. the relevant in-app admin guide
2. the matching wiki page
3. the public docs or API docs if installers, owners, or developers are affected

## Documentation habit

If you are checking whether a wiki page is still current, compare it against:

- the matching admin page
- **Admin > Docs**
- the current README and changelog for broader operator-facing behavior changes
