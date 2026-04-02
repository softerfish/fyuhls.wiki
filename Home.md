# fyuhls wiki

Use these files when you need more than a tooltip or a page guide:

- full setup steps
- recommended launch defaults
- operational checklists
- troubleshooting paths
- notes about how settings interact with each other

## recommended reading order for a new owner

1. [Installation and Deployment](Installation-and-Deployment)
2. [Config Hub Reference](Config-Hub-Reference)
3. [Storage Nodes](Storage-Nodes)
4. [Backblaze B2 Setup](Backblaze-B2-Setup)
5. [Uploads and Downloads](Uploads-and-Downloads)
6. [Nginx Setup](Nginx-Setup)
7. [Packages](Packages)
8. [Email and SMTP](Email-and-SMTP)
9. [Cloudflare Setup](Cloudflare-Setup)
10. [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
11. [ProxyCheck Setup](ProxyCheck-Setup)
12. [Rewards and Withdrawals](Rewards-and-Withdrawals)
13. [Rewards Fraud](Rewards-Fraud)
14. [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
15. [Requests and Compliance](Requests-and-Compliance)
16. [Two-Factor Auth](Two-Factor-Auth)
17. [Public API](Public-API)
18. [Plugin Development](Plugin-Development)
19. [Theme Overrides and Branding](Theme-Overrides-and-Branding)
20. [System Status and Diagnostics](System-Status-and-Diagnostics)
21. [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin)

## what each file is for

### core setup

- [Installation and Deployment](Installation-and-Deployment)
  End-to-end install flow, document root, cron, first-run checklist, and launch advice.
- [Config Hub Reference](Config-Hub-Reference)
  Main settings reference for General, Security, Email, Storage, Monetization, SEO, Downloads, Uploads, and Cron.
- [System Status and Diagnostics](System-Status-and-Diagnostics)
  Health checks, logs, update checks, and support exports.

### storage and delivery

- [Storage Nodes](Storage-Nodes)
  How to plan, add, test, migrate, and retire storage nodes.
- [Backblaze B2 Setup](Backblaze-B2-Setup)
  Detailed B2-specific setup, bucket discovery, endpoint matching, and multipart CORS repair.
- [Nginx Setup](Nginx-Setup)
  Recommended Nginx handoff and completion-log setup for faster local-file delivery.
- [Uploads and Downloads](Uploads-and-Downloads)
  Upload rules, delivery modes, package interactions, and active download tracking.

### accounts and packages

- [Packages](Packages)
  Package design, limits, testing strategy, and interactions with downloads and monetization.
- [Two-Factor Auth](Two-Factor-Auth)
  2FA rollout and enforcement planning.
- [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin)
  How the demo-admin model works, what is redacted, and how to assign or clear the demo admin account.

### trust, abuse, and network intelligence

- [Cloudflare Setup](Cloudflare-Setup)
  Cloudflare proxying, SSL mode, trusted proxy sync, and real-IP handling.
- [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
  Turnstile widget creation, recommended modes, placements, and verification testing.
- [ProxyCheck Setup](ProxyCheck-Setup)
  VPN and proxy intelligence or enforcement.
- [Requests and Compliance](Requests-and-Compliance)
  Contact, abuse, and DMCA operating flow.

### monetization and payments

- [Rewards and Withdrawals](Rewards-and-Withdrawals)
  Rewards configuration, payout flow, and withdrawal handling.
- [Rewards Fraud](Rewards-Fraud)
  Fraud scoring, review rules, and operational habits.
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments)
  Checkout setup and payment testing.

### integration and developer docs

- [Email and SMTP](Email-and-SMTP)
  SMTP setup, testing, queue behavior, and template handling.
- [Public API](Public-API)
  API tokens, scopes, multipart uploads, managed uploads, file metadata, and signed download links.
- [Plugin Development](Plugin-Development)
  Plugin structure, schema hooks, and guardrails for extending Fyuhls.
- [Theme Overrides and Branding](Theme-Overrides-and-Branding)
  Safe frontend overrides, header and footer replacement, and branding workflow.

## maintenance rule

When a product behavior changes, update three places together:

1. the relevant admin page guide
2. the matching page in the fyuhls wiki
3. the public documentation set if the change affects installers, API users, or site owners
