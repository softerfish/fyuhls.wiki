# config hub reference

This guide explains what each Config Hub area controls, what each setting affects in the live site, and what to review before changing it.

## before changing anything

1. record the current value first if the setting affects login, downloads, storage, or email
2. save one logical group of changes at a time
3. re-test the matching user flow after each high-impact change
4. use maintenance mode before changing storage, download delivery, or core auth rules on a live site

## where the installer and database pieces fit

- the installer writes the live database pointer to `config/database.php`
- the setup SQL file lives in the top-level `database/` folder until installation is complete
- once the site is installed, the `database/` folder is only a setup artifact and should be deleted
- if you need to reinstall from scratch, remove `config/database.php` first and then run `install.php` again

## general

### site name

- changes the branded name used across the frontend, admin area, and system emails
- use the exact public-facing brand you want users to see

### admin notification email

- receives admin-facing alerts such as abuse, DMCA, and operational notifications
- use a monitored mailbox, not a placeholder

### reserved usernames

- blocks public registration of sensitive or misleading names
- enter a comma-separated list such as `admin,support,staff`

### allow new registrations

- opens or closes the public signup flow

### require email verification

- forces users to confirm their email before full access
- recommended for public installs

### show powered by in footer

- changes public branding only

### maintenance mode

- restricts the site to admins during upgrades or major changes

### demo mode

- enables the demo-account model
- the demo admin is the designated read-only admin account
- other admins continue to work normally

### ffmpeg enabled and ffmpeg path

- control server-side media-processing features
- use a real binary path such as `/usr/bin/ffmpeg`

## common configuration troubleshooting

### settings save but behavior does not change

- re-test the exact matching user flow after save
- check the Status page for application errors
- make sure the setting is being changed on the correct tab and not overridden by package or delivery rules

### links or redirects behave strangely

- confirm the site base URL is correct
- confirm Cloudflare, reverse-proxy, and SSL settings match the real deployment

### reinstall confusion

- `config/database.php` is the runtime database pointer, not a disposable setup note
- the disposable setup artifact is the `database/` folder that contains the schema file

## security

### vpn / proxy protection mode

- `Enforcement Mode` blocks VPN and proxy traffic
- `Intelligence Mode` allows traffic but stores intelligence for fraud analysis

### proxycheck.io api key

- required for ProxyCheck-backed network intelligence or enforcement

### vpn / proxy whitelist

- allows trusted IPs or ranges to bypass VPN/proxy handling

### login and registration rate limits

- limit login and signup bursts
- lower values are stricter

### enable 2fa and enforcement start date

- turn on the built-in 2FA system
- optionally set a future enforcement date

### turnstile keys

- power captcha protection on selected forms
- if the keys are blank, the placements do nothing

### turnstile placements

Current placement set:

- `Login`
- `User Registration`
- `Guest Download`
- `Free User Download`
- `Report File`
- `Contact Us`
- `DMCA Form`

Practical note:

- if you choose Cloudflare Turnstile `Invisible` mode, users who submit very quickly can occasionally see `Please complete the captcha.` because the background token was not ready yet
- `Managed` mode is the best default for most Fyuhls installs

### trust cloudflare headers

- makes fyuhls trust Cloudflare visitor IP headers
- only enable this if the site is actually behind Cloudflare

### sync cloudflare ip ranges

- refreshes the trusted Cloudflare proxy ranges

### encryption migration and database health

- help review encryption status
- encrypt remaining legacy plaintext rows
- repair schema drift when needed

## email

### smtp host / port / encryption / auth

- define how fyuhls connects to your mail provider

### from address

- sets the sender address users will see

### sending rate limit

- controls how quickly queued mail is sent

### email templates

- let you edit built-in subjects and message bodies for account, security, rewards, and payment mail

## storage

### add node

- creates a new local or object-storage target

### edit node

- changes credentials, path, status, or delivery behavior for an existing node

### b2 helper tools

- `Load / Reload My B2 Buckets` discovers buckets and helps fill region and endpoint
- `Apply Fyuhls CORS` writes the recommended browser-upload CORS rule to the selected B2 bucket

### migrate files

- moves stored objects between nodes without changing the user-facing file record

### default / read-only / disabled

- control where new uploads go and whether a node is still writable

## monetization

### enable rewards

- master switch for uploader rewards, earnings, and withdrawals

### enable affiliate program

- turns on referral commissions and depends on rewards

### monetization model

Typical options:

- `PPD`
- `PPS`
- `Mixed`

### ppd limits

Common controls include:

- IP reward limit
- min or max file size
- min download progress
- earnings caps
- guest-only reward counting
- proxy/VPN counting rules

### video watch thresholds

- apply to media-watch verification, not ordinary ZIP or file downloads

### withdrawal methods

- control which payout methods users can request

### stripe and paypal keys

- enable paid package checkout and webhook validation

### ad placements

- control the ad code shown on monetized download experiences

## seo

### homepage metadata

- controls titles, descriptions, intro copy, and search-facing branding

### title and description templates

- control generated metadata for public file pages and other public content

### sitemap and robots

- control crawl invitations, sitemap output, and robots rules

### verification tokens and custom head code

- handle search-console ownership checks and approved metadata snippets

## downloads

### guest and free-user rules

- control who can download and what friction applies

### active download tracking

- tracks app-controlled downloads so package concurrent-download limits can be enforced

### delivery mode

- controls whether downloads use PHP, Nginx, Apache, LiteSpeed, or direct object-storage paths where allowed

### cdn or signed-origin behavior

- control how public object-storage files may be delivered

## uploads

### require login for uploads

- controls whether guests can upload

### chunk size and multipart-friendly settings

- affect reliability and performance for larger uploads

### allowed extensions

- restrict which file types users can upload

### deduplication

- allows fyuhls to reuse an existing stored object when checksum and size match

## cron jobs

### heartbeat cron path

- keeps cleanup, queue work, reward processing, and maintenance running

### manual cron trigger

- lets admins manually test the cron runner
