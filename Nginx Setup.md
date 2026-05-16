# Nginx Setup

This page covers the Nginx-specific delivery and logging path for fyuhls.

Use it when you want the common high-performance local-storage pattern:

- Fyuhls approves access
- Nginx serves the file
- completion-aware workflows can still feed trustworthy events back into the app

## Main reasons to use it

- faster local-file delivery
- lower PHP overhead on downloads
- better threshold-based completion tracking when the completion log is configured

## Core concepts

- fyuhls authorizes the download
- Nginx performs the actual file handoff
- completion logs can feed back into payout or verification-sensitive flows

This is one of the clearest cases where the user-facing download page and the actual byte-delivery path are different.

## Required checks

- Nginx handoff headers are configured correctly
- the completion log path matches the path configured in fyuhls
- the log file is writable by Nginx and readable by the app
- the local storage path actually matches what Nginx is allowed to serve

## Current operating notes

- the Nginx completion log path is validated strictly
- the example Nginx config includes a `/storage/` deny reminder
- System Status helps you see whether traffic is app-controlled, signed-origin, or CDN-eligible
- Scaling Guide helps explain whether Nginx handoff is actually reducing app load the way you expect

## Troubleshooting

If downloads work but completion-sensitive behavior does not:

- check the completion log path
- check cron
- check the Nginx completion log ingestion task

If downloads fail outright:

- verify handoff config first
- then test a normal PHP delivery path to isolate whether the break is in Nginx or the app

## Related pages

- [Local Storage](Local-Storage)
- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Scaling Guide](Scaling-Guide)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
