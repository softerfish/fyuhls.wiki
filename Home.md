# fyuhls wiki

This wiki is the operator handbook for fyuhls `v0.1.2`.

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
10. [System Status and Diagnostics](System-Status-and-Diagnostics)
11. [Email and SMTP](Email-and-SMTP)
12. [Packages](Packages)
13. [Nginx Setup](Nginx-Setup)
14. [Cloudflare Setup](Cloudflare-Setup)
15. [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
16. [ProxyCheck Setup](ProxyCheck-Setup)
17. [Rewards and Withdrawals](Rewards-and-Withdrawals)
18. [Rewards Fraud](Rewards-Fraud)
19. [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
20. [Requests and Compliance](Requests-and-Compliance)
21. [Two-Factor Auth](Two-Factor-Auth)
22. [Public API](Public-API)
23. [Plugin Development](Plugin-Development)
24. [Theme Overrides and Branding](Theme-Overrides-and-Branding)
25. [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin)

## What changed in v0.1.2

- installer and hidden-config handling were hardened
- updater preview/apply behavior was rebuilt around safer core-file ownership rules
- download pages were refactored onto shared rendering paths and partials
- file manager behavior expanded with better bulk actions, live updates, and filtering
- admin dashboard became more action-focused with attention strips and clickable metric chips
- API and share-field behavior were updated to match the current download page architecture

## Page map

### Core setup

- [Installation and Deployment](Installation-and-Deployment)
- [Config Hub Reference](Config-Hub-Reference)
- [System Status and Diagnostics](System-Status-and-Diagnostics)

### Storage and delivery

- [Storage Nodes](Storage-Nodes)
- [Local Storage](Local-Storage)
- [Wasabi Setup](Wasabi-Setup)
- [Cloudflare R2 Setup](Cloudflare-R2-Setup)
- [Backblaze B2 Setup](Backblaze-B2-Setup)
- [S3 Compatible Setup](S3-Compatible-Setup)
- [Nginx Setup](Nginx-Setup)
- [Uploads and Downloads](Uploads-and-Downloads)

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
