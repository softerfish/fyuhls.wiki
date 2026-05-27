# Application Logs

Application Logs is the quick operator view for recent redacted log lines. Use it when you already know the issue should be in the log and you want the newest lines fast.

## When to use this page

Use Application Logs when:

- you just reproduced a problem
- you need the newest lines without opening broader diagnostics
- you want to confirm whether an issue is recurring right now

Use another page instead when:

- you still need broad environment triage: [System Status and Diagnostics](System-Status-and-Diagnostics)
- you need a sanitized escalation bundle: [Support Center and Support Bundles](Support-Center-and-Support-Bundles)

## What the page shows

- newest lines first
- redacted output for obvious secrets and sensitive values
- current log-size signal so you can spot runaway growth

This is a recent-troubleshooting surface, not long-term retention or analytics.

## Good workflow

1. Reproduce the issue first.
2. Read the newest lines plus surrounding context.
3. Do not stop at the first generic error message if the next lines explain the cause.
4. Clear logs only when you want a clean troubleshooting window.

## When to clear logs

Clear logs on purpose, not as routine housekeeping.

Good reasons:

- you want a short clean window before reproducing a bug
- you want to separate a new incident from old noise

Bad reasons:

- the file looks busy
- you want to hide operational noise without investigating it

## What common patterns usually mean

- repeated cron or queue errors: check [Cron and Heartbeat](Cron-and-Heartbeat)
- repeated storage or delivery errors: check [Storage Nodes](Storage-Nodes) and [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- repeated mail failures: check [Email and SMTP](Email-and-SMTP)
- repeated auth, captcha, or proxy errors: check [Security Operations](Security-Operations)

## Related pages

- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Support Center and Support Bundles](Support-Center-and-Support-Bundles)
- [Cron and Heartbeat](Cron-and-Heartbeat)
- [Security Operations](Security-Operations)
