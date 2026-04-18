# Uploads and Downloads

This page covers the main upload and delivery behavior users feel directly.

## Upload side

fyuhls supports:

- chunked uploads
- duplicate detection
- remote URL uploads
- package-based limits
- extension allowlists

## Download side

Downloads can be:

- app-controlled
- CDN redirected
- signed-origin object delivery
- Nginx, Apache, or LiteSpeed handoff

The app decides the actual path based on:

- file visibility
- storage backend
- download settings
- package rules
- verification and progress requirements

## v0.1.2 upload and download changes

- shared download pages now use a cleaner internal architecture with reusable partials
- daily limit states and download state pages are more consistent
- file-manager bulk behavior is better
- upload errors are clearer than the older generic failure path
- download/share behavior is more consistent with current page links and share fields

## File manager highlights

Current file-manager behavior includes:

- bulk selection and actions
- search and filter chips
- largest-first sorting
- live updates for several actions
- cleaner grid/list handling

## Operator checks after changing upload or download settings

- upload a small file
- upload a large file
- try a blocked extension
- test a public download page
- test a private or protected download path
- test one file-manager download action

## Active tracking and completion

If you rely on concurrency-sensitive or payout-sensitive download behavior, also verify:

- active download tracking
- completion logs
- cron ingestion jobs
- the delivery diagnostics section in System Status
