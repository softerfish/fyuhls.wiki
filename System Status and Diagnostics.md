# System Status and Diagnostics

Use **System Status** as the operator triage page.

It is the place to answer:

- what needs attention right now
- whether updates are pending
- whether uploads or downloads are drifting out of line
- whether cron, storage, or delivery problems are starting to affect users
- whether update, queue, or delivery drift is becoming an operator risk

## How the page is organized

The page is intentionally split into operational sections:

- Triage First
- Action Center
- Updates
- App Health
- Upload Pipeline
- Storage and Reservations
- Download and Delivery
- Support Diagnostics
- Logs

Read it in that order when you are investigating a live issue.

## Triage First

The top summary is there to answer the quickest questions:

- are there recent errors
- is cron fresh
- is update attention needed
- is the upload pipeline backing up
- is delivery drifting into a risky state

If the top strip looks healthy, you usually do not need to read every deeper section.

## Action Center

This area is for next steps, not passive monitoring.

Use it when you need to jump directly into:

- update handling
- storage review
- support export
- queue or upload cleanup
- related admin pages

Treat it as the "where do I go from here" row.

## Updates

The Updates section now sits near the top on purpose.

Use it to review:

- whether a newer build is available
- whether the update package was fetched cleanly
- whether the current install can safely proceed with the updater

If the page shows **Update check failed** or **Latest release: Unavailable**, see [Updater GitHub Release Check Troubleshooting](Updater-GitHub-Release-Check-Troubleshooting).

If an update is available, that notice also surfaces in the admin navigation under **Infrastructure** and points you back here.

## App Health

This section is for the baseline environment checks.

Expect it to cover things like:

- PHP version and extensions
- database health
- writable-path checks
- encryption and schema visibility
- environment assumptions the app depends on

If a user-facing feature feels broken across the whole site, start here before digging into a narrower workflow.

## Upload Pipeline

Use this when uploads are:

- hanging
- taking too long to finish
- failing after transfer
- leaving behind stale multipart sessions

The upload area is most useful when paired with:

- [Uploads and Downloads](Uploads-and-Downloads)
- [Storage Nodes](Storage-Nodes)
- [Cron and Heartbeat](Cron-and-Heartbeat)

Common things to check:

- stale sessions
- part-upload completion health
- background cleanup drift
- storage-specific upload errors

## Storage and Reservations

This section is for the inventory and reservation side of file handling.

Use it to review:

- reservation cleanup
- stale object claims
- storage pressure
- server availability
- provider-specific drift

If a file exists in the database but the underlying object looks wrong, this is one of the first places to inspect.

## Download and Delivery

Use this section when users report:

- failed downloads
- completion not being recorded
- CDN or redirect confusion
- different download behavior than expected

This area helps you understand whether the site is currently favoring:

- app-controlled delivery
- storage- or CDN-led delivery after Fyuhls approves the request
- CDN-backed public delivery

That matters for support, monetization, and abuse-sensitive workflows.

If you need the plain-language tradeoff view instead of the deep diagnostics view, use [Scaling Guide](Scaling-Guide) alongside this page.

## Support Diagnostics

Support Diagnostics is the bridge between live status and escalation.

Use it to understand whether the site is ready to produce:

- clean support bundles
- recent environment context
- useful logs for handoff

If you are about to open a vendor ticket or hand the issue to another admin, check this area before exporting.

## Logs

The Logs section is for recent diagnostic context, not for reading the entire history of the install.

Use it to:

- confirm the timing of a fresh issue
- spot repeated warnings
- correlate upload or delivery failures
- verify whether the same error is still happening

If logs are too noisy, fix the underlying issue instead of using the page as a long-term log browser.

## Good operator flow

1. Check the top triage strip.
2. Review Updates if any notice is active.
3. Inspect the matching operational section.
4. Jump out through Action Center if the issue belongs elsewhere.
5. Export support context only after you have confirmed what kind of failure you are looking at.

## Related pages

- [Cron and Heartbeat](Cron-and-Heartbeat)
- [Config Hub Reference](Config-Hub-Reference)
- [Scaling Guide](Scaling-Guide)
- [Storage Nodes](Storage-Nodes)
- [Support Center and Support Bundles](Support-Center-and-Support-Bundles)
