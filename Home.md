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
4. [Uploads and Downloads](Uploads-and-Downloads)
5. [System Status and Diagnostics](System-Status-and-Diagnostics)
6. [Email and SMTP](Email-and-SMTP)
7. [Packages](Packages)
8. [Nginx Setup](Nginx-Setup)
9. [Cloudflare Setup](Cloudflare-Setup)
10. [Backblaze B2 Setup](Backblaze-B2-Setup)
11. [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
12. [ProxyCheck Setup](ProxyCheck-Setup)
13. [Rewards and Withdrawals](Rewards-and-Withdrawals)
14. [Rewards Fraud](Rewards-Fraud)
15. [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
16. [Requests and Compliance](Requests-and-Compliance)
17. [Two-Factor Auth](Two-Factor-Auth)
18. [Public API](Public-API)
19. [Plugin Development](Plugin-Development)
20. [Theme Overrides and Branding](Theme-Overrides-and-Branding)
21. [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin)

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
- [Backblaze B2 Setup](Backblaze-B2-Setup)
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
