# Find the Right Page

Use this page when you know the job you need to do, but you do not know which wiki page covers it.

## Most common operator tasks

| If you need to... | Start here | Then read |
| --- | --- | --- |
| install fyuhls for the first time | [Installation and Deployment](Installation-and-Deployment) | [Config Hub Guide](Config-Hub-Guide) |
| understand where a setting lives in Config Hub | [Config Hub Guide](Config-Hub-Guide) | [Config Hub Reference](Config-Hub-Reference) |
| configure storage nodes or delivery | [Storage Nodes](Storage-Nodes) | [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods) |
| fix upload or download behavior | [Uploads and Downloads](Uploads-and-Downloads) | [File Manager Guide](File-Manager-Guide) |
| decide between local, object, CDN, or Nginx delivery | [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods) | [Scaling Guide](Scaling-Guide) |
| review rewards, withdrawals, or payout rules | [Rewards and Withdrawals](Rewards-and-Withdrawals) | [Creator Rewards](Creator-Rewards) |
| investigate suspicious reward activity | [Rewards Fraud](Rewards-Fraud) | [Investigations](Investigations) |
| work tickets, abuse, or DMCA requests | [Requests and Compliance](Requests-and-Compliance) | [Tickets](Tickets) |
| review staff actions or delegated access | [Staff Permissions and Activity](Staff-Permissions-and-Activity) | [Investigations](Investigations) |
| debug the system, queues, logs, or heartbeats | [System Status and Diagnostics](System-Status-and-Diagnostics) | [Cron and Heartbeat](Cron-and-Heartbeat) |
| extend fyuhls with code | [Plugins](Plugins) | [Plugin Development](Plugin-Development) |

## By problem statement

### Setup and deployment

- "I am installing fyuhls for the first time."  
  Read [Installation and Deployment](Installation-and-Deployment).
- "I finished installing, but I do not know what to configure next."  
  Read [Config Hub Guide](Config-Hub-Guide).
- "I know a setting exists, but I need the exact tab or field name."  
  Read [Config Hub Reference](Config-Hub-Reference).
- "I need SMTP, anti-bot, proxy, or account protection basics."  
  Read [Email and SMTP](Email-and-SMTP), [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup), [ProxyCheck Setup](ProxyCheck-Setup), and [Two-Factor Auth](Two-Factor-Auth).

### Storage, upload, and delivery

- "I need to add or compare storage providers."  
  Read [Storage Nodes](Storage-Nodes).
- "I am using local disk storage."  
  Read [Local Storage](Local-Storage).
- "I am using Wasabi, R2, B2, or another S3-style provider."  
  Read [Wasabi Setup](Wasabi-Setup), [Cloudflare R2 Setup](Cloudflare-R2-Setup), [Backblaze B2 Setup](Backblaze-B2-Setup), or [S3 Compatible Setup](S3-Compatible-Setup).
- "I need to understand upload limits, link behavior, or file operations."  
  Read [Uploads and Downloads](Uploads-and-Downloads).
- "I need to understand byte delivery, redirect mode, CDN paths, or Nginx handoff."  
  Read [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods) and [Nginx Setup](Nginx-Setup).
- "I need the high-level performance tradeoffs."  
  Read [Scaling Guide](Scaling-Guide).

### Accounts, packages, and subscriptions

- "I need to understand user state, package assignment, or account controls."  
  Read [Users](Users).
- "I need package behavior, package limits, or plan structure."  
  Read [Packages](Packages).
- "I need recurring billing, premium state, or subscription behavior."  
  Read [Subscriptions](Subscriptions).
- "I need to grant premium manually or fix an offline subscription case."  
  Read [Manual Subscription and Offline Premium Grants](Manual-Subscription-and-Offline-Premium-Grants).
- "I need the user-facing file workspace behavior."  
  Read [File Manager Guide](File-Manager-Guide).

### Monetization, payouts, and campaigns

- "I need the core rewards model."  
  Read [Creator Rewards](Creator-Rewards).
- "I need payout or withdrawal operations."  
  Read [Rewards and Withdrawals](Rewards-and-Withdrawals).
- "I need suspicious-rewards review and hold logic."  
  Read [Rewards Fraud](Rewards-Fraud).
- "I need coupon campaigns or discount setup."  
  Read [Coupons](Coupons).
- "I need payment gateway setup."  
  Read [Stripe and PayPal Payments](Stripe-and-PayPal-Payments).
- "I need provider-specific setup or sandbox instructions."  
  Read [Stripe Checkout Setup](Stripe-Checkout-Setup), [Stripe Test Mode Setup](Stripe-Test-Mode-Setup), [PayPal Checkout Setup](PayPal-Checkout-Setup), and [PayPal Sandbox Setup](PayPal-Sandbox-Setup).
- "I need promotions that are not plain coupons."  
  Read [Bonus Offers](Bonus-Offers).

### Support, compliance, and review

- "I need support ticket behavior."  
  Read [Tickets](Tickets).
- "I need the broader requests queue, abuse, DMCA, or compliance flow."  
  Read [Requests and Compliance](Requests-and-Compliance).
- "I need to review admin actions or delegated visibility."  
  Read [Staff Permissions and Activity](Staff-Permissions-and-Activity).
- "I need deeper operator review across users, files, or suspicious behavior."  
  Read [Investigations](Investigations).

### Operations and diagnostics

- "I need to understand what the dashboard is telling me."  
  Read [Admin Dashboard Guide](Admin-Dashboard-Guide).
- "I need logs."  
  Read [Application Logs](Application-Logs).
- "I need cron, queue, or heartbeat behavior."  
  Read [Cron and Heartbeat](Cron-and-Heartbeat).
- "I need status checks, system health, or support export behavior."  
  Read [System Status and Diagnostics](System-Status-and-Diagnostics) and [Support Center and Support Bundles](Support-Center-and-Support-Bundles).
- "I need live-transfer or node-health views."  
  Read [Live Downloads](Live-Downloads) and [Server Monitoring](Server-Monitoring).
- "I need operator-side security workflow guidance."  
  Read [Security Operations](Security-Operations).

### Developer and customization work

- "I need the API."  
  Read [Public API](Public-API).
- "I need to understand the plugin surface before I build anything."  
  Read [Plugins](Plugins).
- "I am building a plugin right now."  
  Read [Plugin Development](Plugin-Development).
- "I need to change branding, templates, or theme behavior."  
  Read [Theme Overrides and Branding](Theme-Overrides-and-Branding).
- "I need to manage editable public-page content from the admin side."  
  Read [Site Content Editor](Site-Content-Editor).

## By page name

### Core setup

- [Installation and Deployment](Installation-and-Deployment): first install, secure config placement, readiness, and post-install flow.
- [Config Hub Guide](Config-Hub-Guide): practical walkthrough of Config Hub by admin intent.
- [Config Hub Reference](Config-Hub-Reference): field-by-field reference for config tabs.
- [Admin Dashboard Guide](Admin-Dashboard-Guide): how to read and use the admin landing page.
- [Application Logs](Application-Logs): how logs are exposed and when to use them.
- [Scaling Guide](Scaling-Guide): delivery and throughput tradeoffs.
- [Cron and Heartbeat](Cron-and-Heartbeat): scheduled-task model, lock behavior, and manual runs.
- [System Status and Diagnostics](System-Status-and-Diagnostics): runtime checks, health, and diagnostics surfaces.
- [Support Center and Support Bundles](Support-Center-and-Support-Bundles): support export and operator-facing support workflow.
- [Security Operations](Security-Operations): security-focused admin review tasks.
- [Staff Permissions and Activity](Staff-Permissions-and-Activity): delegated access and audit visibility.
- [Investigations](Investigations): deeper review workflows across users, files, and activity.

### Storage and delivery

- [Storage Nodes](Storage-Nodes): storage-node concepts and management.
- [Local Storage](Local-Storage): local-disk storage setup.
- [Wasabi Setup](Wasabi-Setup): Wasabi-specific configuration.
- [Cloudflare R2 Setup](Cloudflare-R2-Setup): Cloudflare R2 storage setup.
- [Backblaze B2 Setup](Backblaze-B2-Setup): Backblaze B2 setup.
- [S3 Compatible Setup](S3-Compatible-Setup): generic S3-style provider setup.
- [Nginx Setup](Nginx-Setup): Nginx delivery and acceleration setup.
- [Uploads and Downloads](Uploads-and-Downloads): runtime file handling behavior and operator controls.
- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods): delivery modes and tradeoffs.
- [File Manager Guide](File-Manager-Guide): account-side file workspace behavior.
- [Link Checker](Link-Checker): link inspection workflow.
- [Live Downloads](Live-Downloads): current-transfer monitoring.
- [Server Monitoring](Server-Monitoring): storage-node health and monitoring.

### Accounts, billing, and monetization

- [Users](Users): account controls and user operations.
- [Packages](Packages): package structure, limits, and admin handling.
- [Subscriptions](Subscriptions): subscription lifecycle and package/billing interactions.
- [Manual Subscription and Offline Premium Grants](Manual-Subscription-and-Offline-Premium-Grants): manual premium intervention workflow.
- [Creator Rewards](Creator-Rewards): the rewards model and operator concerns.
- [Rewards and Withdrawals](Rewards-and-Withdrawals): earnings state and withdrawal handling.
- [Rewards Fraud](Rewards-Fraud): suspicious rewards review.
- [Coupons](Coupons): campaign-style discount setup.
- [Bonus Offers](Bonus-Offers): promotional incentives beyond base rewards.
- [Stripe and PayPal Payments](Stripe-and-PayPal-Payments): payment gateway overview.
- [Stripe Checkout Setup](Stripe-Checkout-Setup): Stripe checkout setup.
- [Stripe Test Mode Setup](Stripe-Test-Mode-Setup): Stripe sandbox/test workflow.
- [PayPal Checkout Setup](PayPal-Checkout-Setup): PayPal checkout setup.
- [PayPal Sandbox Setup](PayPal-Sandbox-Setup): PayPal sandbox workflow.

### Support, compliance, and protection

- [Tickets](Tickets): support ticket workflow.
- [Requests and Compliance](Requests-and-Compliance): unified requests queue, abuse, and DMCA handling.
- [Email and SMTP](Email-and-SMTP): mail delivery configuration.
- [Cloudflare Setup](Cloudflare-Setup): Cloudflare security integration.
- [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup): anti-bot challenge setup.
- [ProxyCheck Setup](ProxyCheck-Setup): IP/proxy-risk screening setup.
- [Two-Factor Auth](Two-Factor-Auth): account and admin 2FA workflow.
- [Demo Mode and Demo Admin](Demo-Mode-and-Demo-Admin): safe demo behavior and read-only admin expectations.

### Developer and customization

- [Public API](Public-API): API surface, workflows, and expectations.
- [Plugins](Plugins): plugin operator view and lifecycle.
- [Plugin Development](Plugin-Development): plugin authoring reference.
- [Theme Overrides and Branding](Theme-Overrides-and-Branding): branding and theme-layer customization.
- [Site Content Editor](Site-Content-Editor): managed content-editing workflow for public pages.

## Search tips

- Search for the problem, not only the page title. Examples: `withdrawal`, `storage`, `turnstile`, `dmca`, `manual subscription`, `plugin`, `SMTP`.
- If you are starting from the product UI, match the admin page name to the wiki page name first.
- If you still are not sure, go back to [Home](Home) and use the role-based or workflow-based paths there.
