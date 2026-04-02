# uploads and downloads guide

This guide covers upload behavior, download behavior, delivery choices, and how those settings interact with packages and monetization.

## upload setup

1. Open `Admin > Config Hub > Uploads`.
2. Decide whether uploads require login.
3. Review chunked or multipart-friendly settings.
4. Set a chunk size that fits your host and storage provider.
5. Choose allowed file extensions.
6. Decide whether deduplication should be enabled.
7. Save.

## upload setting meanings

### require login for uploads

- controls whether guests can upload
- if guest uploads are allowed, make sure the public guest upload entry point is visible and tested

### chunk size

- affects how the client breaks uploads into parts or chunks
- should be large enough for efficiency without making uploads fragile

### allowed file extensions

- defines what users are allowed to upload

### deduplication

- allows fyuhls to reuse an existing stored object when checksum and size match
- users still get separate logical file records

## download setup

1. Open `Admin > Config Hub > Downloads`.
2. Decide whether users must log in to download.
3. Add blocked country codes if needed.
4. Turn on active download tracking if package concurrency rules need it.
5. Pick delivery settings that match your infrastructure and payout goals.
6. Save.

## delivery modes

### app-controlled php

- most universally compatible
- strongest ordinary file-delivery control

### nginx handoff

- faster when configured correctly
- strongest non-PHP option for percent-based standard-file payout verification when the completion log is configured

### apache or litespeed handoff

- can be faster in some environments
- standard-file flows may fall back to PHP when strict percent-based payout verification is required

### direct object-storage delivery

- fastest when allowed
- not always compatible with every package or reward-proof rule

## active download tracking

This matters when you use package concurrent-download limits.

If users hit unexpected download-limit errors, check:

1. package concurrent-download limit
2. active download tracking
3. stale active download rows

## remote url downloads

If you enable background remote URL processing:

1. cron must run every minute
2. otherwise remote jobs queue up and appear stuck

## testing checklist

Whenever you change upload or download settings, test:

1. one small upload
2. one large upload
3. one guest or free-user download
4. one logged-in user download
5. one file on each storage provider you use
6. one duplicate upload if deduplication is enabled
