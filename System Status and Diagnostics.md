# system status and diagnostics guide

System Status is where you validate the health of the install, review errors, inspect logs, and prepare support data.

## what system status is for

Use it to review:

- health checks
- environment status
- application logs
- recent errors
- update status
- support exports
- delivery and storage diagnostics

## application logs

The application log:

- is capped at `25 MB`
- overwrites itself once the cap is hit
- shows the current size in the admin UI

## recent system errors

Use this area when:

- a save behaves strangely
- an upload or download fails
- SMTP tests fail
- cron or storage actions seem broken

## updates

The updates area compares installed and latest release versions.

If it looks stale, remember release data may be cached briefly.

## support exports

Support exports are safer than sharing raw logs directly.

Use them for:

- troubleshooting
- support requests
- environment review
