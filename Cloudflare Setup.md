# cloudflare setup

Cloudflare can help fyuhls with HTTPS, edge protection, bot filtering, and real visitor IP restoration, but only if it is configured deliberately. This page covers the settings that make sense for a file-hosting site and the places where aggressive caching or challenge rules can break uploads, downloads, or admin tools.

## what cloudflare should do for fyuhls

Use Cloudflare to:

- terminate HTTPS cleanly
- hide your origin IP
- restore real visitor IPs to fyuhls
- reduce basic bot and abuse traffic
- optionally front public static assets and public file pages

Do not rely on Cloudflare to:

- replace fyuhls package rules
- replace fyuhls rewards fraud review
- replace origin-side storage and cron reliability
- cache authenticated admin or account pages

## before you enable anything in fyuhls

Make sure these base requirements are already true:

1. your domain is proxied through Cloudflare
2. your origin site works correctly over HTTPS without Cloudflare-specific page rules
3. your origin firewall allows Cloudflare traffic
4. you can still reach cron, API, uploads, and admin pages normally

## recommended cloudflare zone setup

### ssl/tls

Recommended:

- encryption mode: `Full (strict)`
- always use HTTPS: `On`
- automatic HTTPS rewrites: `On`

Avoid:

- `Flexible`

`Flexible` can cause mixed redirect behavior and makes origin security weaker.

### caching

Recommended:

- cache static assets only
- keep HTML and authenticated pages dynamic

Be careful with:

- `/admin`
- `/login`
- `/register`
- `/account`
- `/upload`
- `/download`
- `/api`

These should not be aggressively cached. File hosts have too many signed flows, session-bound flows, and tokenized routes for broad HTML caching to be safe.

### waf and bot settings

Recommended baseline:

- enable standard WAF protections
- use moderate bot controls
- review challenge rules before applying them to uploads or downloads

Be careful not to challenge or block:

- API clients using personal tokens
- large upload flows
- signed download routes
- cron callbacks if you expose them through the web

### dns

Typical pattern:

- proxy the main site hostname through Cloudflare
- proxy any public CDN-like hostname only if you understand the caching impact
- keep purely internal or direct-storage origin hostnames unproxied unless you intentionally want Cloudflare in front of them

## fyuhls settings you should enable

In fyuhls, open:

- `Admin > Config Hub > Security > Cloudflare`

Then:

1. enable `Trust Cloudflare Headers`
2. save
3. click `Sync Cloudflare IP Ranges Now`

This is what allows fyuhls to treat Cloudflare as a trusted proxy and restore the real visitor IP for:

- fraud analysis
- country-aware rules
- abuse reporting
- rate limits
- admin logs
- rewards review

## why the sync matters

`Trust Cloudflare Headers` without synced Cloudflare IP ranges is incomplete.

fyuhls needs both:

1. Cloudflare trust enabled
2. current Cloudflare proxy ranges saved locally

If you enable trust but the proxy list is stale or missing, IP restoration becomes less reliable and security decisions may use the wrong client address.

## recommended cloudflare behavior for a file host

### good defaults

- proxy the main web hostname
- use `Full (strict)` SSL
- keep admin/account/API routes dynamic
- keep signed downloads dynamic
- use Cloudflare mostly for transport, edge filtering, and IP restoration

### use caution with

- full-page caching on tokenized download routes
- aggressive JS challenges on registration, upload, or download pages
- transform rules that rewrite headers used by auth or download flows
- broad bot fight rules that hit API clients

### when you should test carefully

After any Cloudflare change, re-test:

1. public homepage
2. login
3. registration
4. guest upload if enabled
5. account upload
6. guest download
7. free-user download
8. admin login
9. API token request and API upload

## nginx note

If you use Nginx delivery modes or completion logs:

- fyuhls Cloudflare trust fixes PHP-side real-IP handling
- Nginx real-IP configuration fixes `$remote_addr` inside Nginx logs

You need both if:

- the site is behind Cloudflare
- and you rely on Nginx logs for completion tracking, traffic review, or rewards proof

## litespeed and apache note

Cloudflare still helps with IP restoration and edge filtering on LiteSpeed and Apache, but server-assisted file handoff behavior stays controlled by your origin stack and fyuhls delivery rules. Cloudflare should not be used as a substitute for testing your actual download path.

## how to verify it is working

### inside fyuhls

1. open `Admin > Rewards Fraud`
2. check the intelligence and traffic review areas
3. confirm visitor IPs look like real client addresses, not Cloudflare edge IPs

### from the public site

1. submit a form protected by Turnstile or rate limits
2. review the corresponding admin logs or request entries
3. confirm the IP and country data look plausible

## signs of a bad cloudflare setup

Watch for:

- all visitors appearing as a Cloudflare IP
- incorrect country detection
- rate limits hitting the wrong audience
- download links behaving inconsistently under cache
- API calls randomly challenged or blocked

## launch checklist

Before calling the setup done:

1. Cloudflare proxy is enabled for the correct hostname
2. SSL mode is `Full (strict)`
3. `Trust Cloudflare Headers` is on in fyuhls
4. Cloudflare IP ranges were synced
5. login, upload, download, admin, and API flows all work through Cloudflare

## related pages

- [Cloudflare Turnstile Setup](Cloudflare-Turnstile-Setup)
- [ProxyCheck Setup](ProxyCheck-Setup)
- [Rewards Fraud](Rewards-Fraud)
- [Uploads and Downloads](Uploads-and-Downloads)
