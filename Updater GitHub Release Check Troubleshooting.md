# Updater GitHub Release Check Troubleshooting

Use this guide when **Admin > System Status** shows an update warning such as:

```text
Latest release: Unavailable
Updater state: Update check failed
Could not check the latest GitHub release. Try again later or use the manual upgrade path.
```

Fyuhls checks GitHub Releases through PHP. A server can sometimes reach GitHub from the shell with `curl`, while PHP itself still cannot fetch the release JSON. This is common on shared hosting when `allow_url_fopen` is disabled for PHP.

## What the updater is trying to do

Fyuhls reads the updater configuration from:

```text
config/version.php
```

For the official Fyuhls release channel, the updater checks:

```text
https://api.github.com/repos/softerfish/fyuhls/releases/latest
```

The release check uses PHP stream functions. In the current updater path, that means PHP must be allowed to open HTTPS URLs.

The important PHP setting is:

```ini
allow_url_fopen = On
```

Keep this setting separate from:

```ini
allow_url_include = Off
```

`allow_url_fopen` lets PHP read remote files and API responses. `allow_url_include` lets PHP include remote PHP code and should normally stay disabled.

## Quick diagnosis

Run these checks from the hosting account if SSH or Terminal is available.

### 1. Confirm the server can reach GitHub

```bash
curl -I https://api.github.com/repos/softerfish/fyuhls/releases/latest
```

Good results include:

```text
HTTP/2 200
```

or sometimes:

```text
HTTP/2 403
```

A `403` from GitHub can mean rate limiting or a policy response, but it still proves the server can reach GitHub.

Network or DNS problems usually look like:

```text
Could not resolve host
Connection timed out
Connection refused
SSL connection error
```

If this `curl` test fails, the host may be blocking outbound HTTPS, DNS, or GitHub specifically.

### 2. Confirm PHP can fetch the same URL

Run:

```bash
php -r '$ctx=stream_context_create(["http"=>["method"=>"GET","timeout"=>10,"ignore_errors"=>true,"header"=>"Accept: application/vnd.github+json\r\nUser-Agent: Fyuhls-Updater"]]); $json=@file_get_contents("https://api.github.com/repos/softerfish/fyuhls/releases/latest", false, $ctx); var_dump("allow_url_fopen=".ini_get("allow_url_fopen")); var_dump($json !== false, strlen((string)$json)); var_dump($http_response_header ?? null); echo substr((string)$json,0,200), PHP_EOL;'
```

Healthy output should include:

```text
string(17) "allow_url_fopen=1"
bool(true)
```

and the response body should begin with GitHub release JSON, usually something like:

```json
{"url":"https://api.github.com/repos/softerfish/fyuhls/releases/...
```

If you see this:

```text
string(16) "allow_url_fopen="
bool(false)
int(0)
NULL
```

then shell `curl` may work, but PHP cannot fetch the release. Enable `allow_url_fopen` for the PHP version used by the Fyuhls domain.

### 3. Confirm the installed version file

From the Fyuhls project folder, run:

```bash
php -r "var_export(require 'config/version.php'); echo PHP_EOL;"
```

Look for:

```php
'version' => '1.0.1'
```

If the server still shows an older version such as `1.0.0`, the new release files have not been applied to that install yet, or PHP OPcache is still serving old code.

## cPanel fix

cPanel layouts vary by host, but shared hosting usually exposes PHP options in one of these areas:

- **Select PHP Version**
- **MultiPHP INI Editor**
- **MultiPHP Manager**
- **MultiPHP INI Editor** in WHM, if you control the server

### Option A: Select PHP Version

1. Log in to cPanel.
2. Open **Select PHP Version**.
3. Select the PHP version used by the Fyuhls domain.
4. Open **Options**.
5. Find `allow_url_fopen`.
6. Enable it.
7. Save or apply changes.
8. Keep `allow_url_include` disabled if the panel shows it.
9. Return to Fyuhls and click **Refresh Release Check** in **Admin > System Status**.

### Option B: MultiPHP INI Editor

1. Log in to cPanel.
2. Open **MultiPHP INI Editor**.
3. Choose the Fyuhls domain from the domain dropdown.
4. Use **Basic Mode** if `allow_url_fopen` is listed there.
5. Set `allow_url_fopen` to **Enabled** or **On**.
6. Save changes.
7. If `allow_url_fopen` is not listed in Basic Mode, use **Editor Mode** and add or update:

```ini
allow_url_fopen = On
allow_url_include = Off
```

8. Save changes.
9. If the domain uses PHP-FPM and the setting does not apply immediately, restart PHP from the host panel if available, or ask the host to reload PHP-FPM for the account.
10. Re-test with the PHP command in the quick diagnosis section.

### Option C: MultiPHP Manager with PHP-FPM

Some cPanel servers manage domain-level PHP-FPM settings through **MultiPHP Manager**.

1. Open **MultiPHP Manager**.
2. Find the Fyuhls domain.
3. Confirm the domain is using the expected PHP version.
4. If PHP-FPM is enabled, open the domain's **PHP-FPM Settings** if your host exposes that button.
5. Look for **PHP-FPM INI Settings**.
6. Enable **Treat URLs as files** or `allow_url_fopen`.
7. Save or update the settings.
8. Re-test from terminal.

Official cPanel references:

- [MultiPHP INI Editor](https://docs.cpanel.net/whm/software/multiphp-ini-editor/)
- [MultiPHP Manager user domain settings](https://docs.cpanel.net/whm/software/multiphp-manager-for-whm-user-domain-settings/)
- [Managing php.ini directives with PHP-FPM](https://docs.cpanel.net/knowledge-base/web-services/how-to-manage-your-php.ini-directives-with-php-fpm/)

## DirectAdmin fix

DirectAdmin layouts vary by skin and host configuration. The setting may be available as a per-domain PHP setting, a PHP-FPM setting, or a custom `php.ini` directive.

### Option A: Domain PHP Settings

1. Log in to DirectAdmin.
2. Select the user account that owns the Fyuhls domain.
3. Open **Account Manager** or **Domain Setup**.
4. Choose the Fyuhls domain.
5. Look for **PHP Settings**, **PHP Options**, or **Customize PHP Settings**.
6. Find `allow_url_fopen`.
7. Set it to **On**.
8. Save changes.
9. Keep `allow_url_include` set to **Off** if shown.
10. Re-test from terminal.

### Option B: Main domain setting for PHP-FPM

On some DirectAdmin PHP-FPM setups, PHP-FPM uses one PHP-FPM configuration per user. In that case, setting the option on a secondary domain may not affect PHP-FPM for the account.

If changes do not apply:

1. Identify the account's main domain.
2. Open PHP settings for the main domain.
3. Set `allow_url_fopen` to **On** there.
4. Save changes.
5. Wait for DirectAdmin to rewrite/reload PHP-FPM, or ask the host to reload PHP-FPM for the user.
6. Re-test the PHP command.

### Option C: Ask the host to enable it

If the DirectAdmin UI does not expose the setting, ask support:

```text
Please enable allow_url_fopen for the PHP version/PHP-FPM pool used by this domain. The application updater uses PHP file_get_contents() to call:

https://api.github.com/repos/softerfish/fyuhls/releases/latest

Please keep allow_url_include disabled.
```

Official DirectAdmin reference:

- [Per-domain php.ini settings through GUI](https://docs.directadmin.com/changelog/version-1.61.4.html#per-domain-php-ini-settings-through-gui-templates-skins)

## Terminal-only fixes

Use these only if your host allows local PHP configuration files. Some shared hosts ignore one or more of these files depending on PHP handler.

### 1. Check which PHP binary the terminal uses

```bash
which php
php -v
php --ini
```

The command-line PHP version may not be the same PHP version used by the website. If the terminal says `allow_url_fopen=1` but the web app still fails, the web PHP handler may be using a different config.

### 2. Check the setting from terminal

```bash
php -r 'var_dump("allow_url_fopen=".ini_get("allow_url_fopen"));'
```

Good:

```text
string(17) "allow_url_fopen=1"
```

Bad:

```text
string(16) "allow_url_fopen="
```

or:

```text
string(17) "allow_url_fopen=0"
```

### 3. Try a local `.user.ini`

In the web root or the Fyuhls public/application root used by the host, create or edit:

```text
.user.ini
```

Add:

```ini
allow_url_fopen = On
allow_url_include = Off
```

Wait a few minutes. PHP-FPM may cache `.user.ini` values. Then re-test.

If the terminal PHP does not read `.user.ini`, that does not always mean the website will ignore it. `.user.ini` is mainly for CGI/FastCGI/FPM-style web PHP.

### 4. Try a local `php.ini`

Some hosts use local `php.ini` files instead of `.user.ini`.

Create or edit:

```text
php.ini
```

Add:

```ini
allow_url_fopen = On
allow_url_include = Off
```

Then re-test from the web app.

### 5. Do not depend only on `.htaccess`

Older Apache/mod_php setups may support this in `.htaccess`:

```apache
php_value allow_url_fopen On
php_value allow_url_include Off
```

Many modern shared hosts use PHP-FPM, FastCGI, LiteSpeed, or CloudLinux PHP Selector. On those setups, `php_value` in `.htaccess` may be ignored or may cause a `500 Internal Server Error`.

If adding PHP directives to `.htaccess` causes a `500` error, remove those lines and use the hosting panel or ask support.

## If GitHub works in curl but not PHP

This is the most common shared-hosting case.

Example:

```bash
curl -I https://api.github.com/repos/softerfish/fyuhls/releases/latest
```

returns:

```text
HTTP/2 200
```

but:

```bash
php -r '$json=@file_get_contents("https://api.github.com/repos/softerfish/fyuhls/releases/latest"); var_dump(ini_get("allow_url_fopen"), $json !== false);'
```

returns:

```text
string(0) ""
bool(false)
```

That means the server network is fine, but PHP is configured to block URL fopen wrappers. Enable `allow_url_fopen`.

## If both curl and PHP fail

If both tests fail, look for a network, DNS, firewall, or TLS issue.

Ask hosting support:

```text
Can this hosting account make outbound HTTPS requests to api.github.com from both the shell and PHP?

The app checks:
https://api.github.com/repos/softerfish/fyuhls/releases/latest

Shell curl and PHP file_get_contents() both fail. Please check outbound firewall rules, DNS resolution, CA certificates, and PHP OpenSSL support.
```

Also check:

```bash
php -m | grep -i openssl
php -r 'var_dump(extension_loaded("openssl"));'
```

Expected:

```text
bool(true)
```

## If the release check works but the installed version is old

If the release check works but Fyuhls still shows the old installed version, check:

```bash
php -r "var_export(require 'config/version.php'); echo PHP_EOL;"
```

If the file still reports the old version:

1. Upload the full new release again.
2. Make sure `config/version.php` was replaced.
3. Clear OPcache if your host exposes an option for it.
4. Restart PHP-FPM if your host exposes an option for it.
5. Refresh the Fyuhls admin page.

If the server was upgraded manually, make sure preserved local files were not accidentally used to overwrite the new release file. The database config should be preserved, but the release's `config/version.php` should match the installed release.

## If this happened during the 1.0.0 to 1.0.1 upgrade

For an install that already clicked update and then hit schema drift or admin access trouble:

1. Manually upload the 1.0.1 hotfix files.
2. Confirm `config/version.php` says `1.0.1`.
3. Sign in as a staff/admin account.
4. Go to **Admin > Configuration > Security**.
5. Run **Deep Repair**.
6. Return to **Admin > System Status**.
7. Click **Refresh Release Check**.
8. Confirm the updater state is healthy.

If PHP cannot reach GitHub because `allow_url_fopen` is disabled, you can still complete the hotfix through manual upload. The one-click updater will not be reliable until PHP remote URL reads are enabled or the updater is patched to use another transport.

## What to send to hosting support

Use this message if the host needs to change the setting:

```text
My PHP application needs to fetch GitHub release metadata over HTTPS.

The URL is:
https://api.github.com/repos/softerfish/fyuhls/releases/latest

Shell curl can reach the URL, but PHP file_get_contents() returns false and ini_get("allow_url_fopen") is empty or Off.

Please enable allow_url_fopen for the PHP version/PHP-FPM pool used by my domain, and keep allow_url_include disabled.
```

If both shell and PHP fail:

```text
Please check outbound HTTPS from this shared hosting account to api.github.com, DNS resolution, CA certificates, and the PHP OpenSSL extension.
```

## Final checklist

After changing the hosting setting:

```bash
php -r '$ctx=stream_context_create(["http"=>["method"=>"GET","timeout"=>10,"ignore_errors"=>true,"header"=>"Accept: application/vnd.github+json\r\nUser-Agent: Fyuhls-Updater"]]); $json=@file_get_contents("https://api.github.com/repos/softerfish/fyuhls/releases/latest", false, $ctx); var_dump("allow_url_fopen=".ini_get("allow_url_fopen")); var_dump($json !== false, strlen((string)$json)); echo substr((string)$json,0,120), PHP_EOL;'
```

Then in Fyuhls:

1. Open **Admin > System Status**.
2. Click **Refresh Release Check**.
3. Confirm **Latest release** is visible.
4. Confirm **Updater state** is healthy or shows the expected update availability.
5. If an upgrade was partially applied, run **Deep Repair** from **Admin > Configuration > Security**.
