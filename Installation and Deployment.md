# installation and deployment guide

This guide is the long-form install reference for fyuhls.

## server requirements

fyuhls is intended for Linux-based hosting.

Minimum expectations:

- PHP 8.2 or newer
- MySQL or MariaDB
- PDO MySQL
- OpenSSL
- cURL
- sockets
- clean URL support such as Apache `mod_rewrite`

## correct project layout

Upload the full project to a folder outside your public web root when possible.

Typical example:

```text
/home/yourusername/domain.com/fyuhls/
  public/
  src/
  config/
  database/
  storage/
  vendor/
  docs/
```

## correct document root

The web-facing document root should point to:

```text
/home/yourusername/domain.com/fyuhls/public
```

Not the project root.

## installer flow

1. create the database and database user first
2. point the document root to `public/`
3. visit `/install.php`
4. enter database details
5. choose a hidden config path outside the public web root when possible
6. create the initial admin account
7. run `/post_install_check.php`

During setup:

- the schema file is read from the top-level `database/` folder
- after install succeeds, delete the `database/` folder if it still exists

## cron

The heartbeat cron should run every minute.

Typical example:

```text
* * * * * php /home/yourusername/fyuhls/src/Cron/Run.php
```

## large upload baseline

A practical baseline:

- `upload_max_filesize = 256M`
- `post_max_size = 300M`
- `max_execution_time = 3600`
- `memory_limit = 512M`

## after installation

Before launch:

1. configure Config Hub
2. configure storage
3. configure uploads and downloads
4. configure SMTP
5. create packages
6. confirm cron is healthy
7. delete `install.php` and `post_install_check.php`
8. delete the `database/` folder if the installer did not remove it automatically
