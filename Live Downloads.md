# Live Downloads

Live Downloads shows currently tracked download sessions in near real time. Use it when you need to debug concurrency pressure, anti-fraud behavior, or a transfer complaint while the event is still live.

## What this page is for

Use Live Downloads to:

- see active transfer sessions
- match download pressure to a user, guest, or IP
- investigate concurrency complaints
- understand whether one file or one downloader is driving a spike

This page is most useful during the incident, not hours later after cleanup has removed stale rows.

## Before you trust an empty page

If the page is empty when it should not be, check:

- active-download tracking is enabled
- cron is healthy enough to manage cleanup
- you are looking during a real transfer window

Related guide: [Config Hub Guide](Config-Hub-Guide)

## What the columns mean

- File ID / Filename: the file being transferred
- Downloader IP: the recorded client IP
- User ID: the logged-in user, or guest when unauthenticated
- Started At / Time Elapsed: how long the transfer has been active

## Good workflow

1. Confirm tracking is enabled.
2. Match the session to a user or guest.
3. Compare what you see with the user's package and download rules.
4. Cross-check delivery mode if behavior looks different than expected.

## Operational caveats

- tracking adds database write activity
- tracking retains connection metadata
- stale phantom rows usually mean cron or cleanup health needs attention

Keep it enabled when you need concurrency enforcement, fraud review, or support diagnostics. If you do not need those things, review whether the privacy and write-amplification tradeoff still makes sense for your install.

## Related pages

- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Packages](Packages)
- [Rewards Fraud](Rewards-Fraud)
- [Cron and Heartbeat](Cron-and-Heartbeat)
