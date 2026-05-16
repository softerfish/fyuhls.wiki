# Installation and Deployment

This page is the practical install guide for fyuhls.

It now follows the same clearer step-by-step flow as the README so first-time operators are not switching between two different installation stories.

Use it together with:

- [Config Hub Reference](Config-Hub-Reference)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Storage Nodes](Storage-Nodes)

## What you need before starting

Have these ready before you run the installer:

- a domain name
- Linux hosting
- a MySQL or MariaDB database
- a database user with the right privileges
- SMTP details if you want verification, password reset, and notifications working right away

## Server requirements

fyuhls is intended for Linux-based hosting only.

Your environment must support:

- PHP 8.2 or higher
- MySQL 5.7+ or MariaDB 10.3+
- PDO
- PDO MySQL
- OpenSSL
- JSON
- cURL
- Sockets
- URL rewriting support

Recommended or feature-dependent extensions:

- `gd` for image thumbnails and related diagnostics
- `zip` / `ZipArchive` for plugin ZIP uploads and the in-app updater

Important:

- create the database and database user before you run the installer
- grant that user access to the database first

## Large-upload baseline

For 2 GB+ style deployments, you still need sane PHP and web-server limits even though fyuhls now uses multipart direct-to-storage uploads for object-storage backends.

Recommended starting point:

- `upload_max_filesize = 256M`
- `post_max_size = 300M`
- `max_execution_time = 3600`
- `memory_limit = 512M`

What that means in practice:

- PHP request size is no longer the true ceiling for large multipart object-storage uploads
- the real ceiling comes from package limits, storage quotas, and backend capacity

If you use B2, R2, Wasabi, or generic S3-compatible storage for browser multipart uploads, make sure bucket CORS allows:

- `PUT`
- `GET`
- `HEAD`

And exposes:

- `ETag`

Without that, direct multipart uploads and resume behavior will fail even if the credentials are correct.

## Step 1 - Extract and upload the files

### 1A - Extract the release locally

1. Find the downloaded `.zip`.
2. Extract it on your computer.
3. Confirm you can see folders like:
   - `public`
   - `src`
   - `config`
   - `storage`
   - `themes`
   - `vendor`

### 1B - Create an application folder above the public web root

Do **not** upload the app straight into `public_html`.

Instead:

- create a folder such as `fyuhls` above the public web root when possible
- keep `public/` as the only web-facing directory

Example structure:

```text
/home/yourusername/domain.com/fyuhls/
				     public/   <-- this is the only folder your visitors should access
				     src/
				     database/
				     config/
				     storage/
				     themes/
				     vendor/
				     README.md
				     composer.json
				     composer.lock
				     LICENSE
				     nginx.conf.example
```

### 1C - Upload the full application

Upload the **entire contents** of the release into that application folder.

Do not leave behind only `public/` or only part of the tree. The installer expects the normal project structure.

## Step 2 - Point your domain to the application

Point the domain document root to the `public/` directory inside the application folder.

### cPanel

1. Open **Domains**.
2. Find the domain and choose **Manage**.
3. Change the document root to something like:
   - `/home/yourusername/domain.com/fyuhls/public`
4. Save it.

Depending on the host, you may enter a shorter relative path and let the panel expand it. Check the final saved path in the file manager.

### DirectAdmin

1. Open **Domain Setup**.
2. Click the domain.
3. Change the document root or public HTML path to something like:
   - `/home/yourusername/domain.com/fyuhls/public`
4. Save it.

## Step 3 - Create a database

1. Open the database area in your hosting panel.
2. Create a new database.
3. Create a new database user with a strong password.
4. Add that user to the database.
5. Grant the needed privileges.

If you are on shared hosting, remember that the real database username may include the hosting-account prefix.

## Step 4 - Run the installer

1. Visit:
   - `https://yourdomain.com/install.php`
2. Follow the installer to connect the database and create the first admin account.
3. Let fyuhls generate the hidden config path automatically when possible.

Current installer behavior to expect:

- it enforces HTTPS outside local development
- hidden config targets are restricted to safe absolute `.php` files
- unsafe config targets inside the webroot or normal config directory are blocked
- the app can auto-rotate an insecure default `app_key` when the hidden config file is writable

If the installer says it cannot create or write the secure config directory:

- create that directory manually
- grant the PHP user temporary write access
- rerun the installer so it can finish cleanly

## Step 5 - Post-install configuration

### Post-install self-test

Right after installation:

1. Open `/post_install_check.php`.
2. Review writable paths, required extensions, and basic environment health.
3. If the installer or self-test files still exist after setup, remove them manually when you are done.

### Config Hub

Most day-to-day setup now lives in **Admin > Config Hub**.

Recommended order:

1. **General** for site name, registration behavior, and core public-site options
2. **Security** for login protections, IP controls, captcha, email verification, two-factor rules, and VPN/proxy mode
3. **Email** for SMTP, test email, and templates
4. **Storage** for local or external file servers plus browser-upload CORS guidance
5. **Uploads** and **Downloads** for limits, chunking, direct-link behavior, guest/free-user rules, and download-state behavior
6. **Link Checker** for the public footer tool and copy-to-account behavior
7. **SEO** for titles, metadata templates, sitemap/robots, and verification tags
8. **Requests** for Contact, Abuse, and DMCA handling
9. **Tickets** for support inbox behavior, reminders, and notifications
10. **Site Content** for public Homepage, FAQ, Creator Rewards, and API copy

### Public API

fyuhls includes:

- the frontend API reference at `/api`
- the OpenAPI document at `/api/v1/openapi.json`
- the longer [Public API](Public-API) guide in the wiki

### Creator rewards and monetization

If you plan to use rewards:

1. Open **Admin > Config Hub > Monetization**.
2. Enable the models you want:
   - `PPD`
   - `PPS`
   - `Hybrid`
3. Set payout methods, rates, thresholds, anti-abuse rules, and bonus-offer behavior.
4. Review whether the user-facing rewards, referral, and promotions areas should be visible on the site.

### Automation heartbeat

fyuhls expects one cron entry every minute:

```bash
* * * * * php /home/yourusername/fyuhls/src/Cron/Run.php
```

Replace both the PHP binary and the install path with the real values for your server.

Without cron:

- cleanup will drift
- email queue work will stall
- dashboard cached stats may fall back to live mode
- reward and fraud jobs will not process
- multipart upload expiry, stale reservation release, and reconciliation work will not run

## Installing from source

If you are deploying directly from the repository instead of a packaged release:

1. Run `composer install --no-dev --optimize-autoloader` on the server so `vendor/` exists.
2. Make sure runtime directories are writable, especially:
   - `storage/`
   - `src/Plugin/`
3. Point the domain to `public/`.
4. Continue with the normal installer flow.

## Good deployment habits

- treat storage-path changes as infrastructure changes, not cosmetic edits
- test one upload, one download, one delete, and one password-reset flow after deployment
- if using object storage, validate bucket CORS and delivery behavior before public launch
- if using updater preview/apply, review the preview report before applying changes on a modified install
- review packages, rewards, and payout settings before public launch

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Storage Nodes](Storage-Nodes)
- [Cron and Heartbeat](Cron-and-Heartbeat)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Public API](Public-API)
