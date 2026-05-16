# Backblaze B2 Setup

Use this page when fyuhls will store files on Backblaze B2.

Use it together with:

- [Storage Nodes](Storage-Nodes)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Public API](Public-API)

## What to prepare

- B2 bucket
- B2 key ID
- B2 application key
- correct endpoint or bucket region details

## In fyuhls

1. Open Storage Nodes.
2. Add a new B2-backed node.
3. Enter credentials carefully.
4. Test the connection.
5. Confirm the bucket resolves correctly.
6. Apply Fyuhls CORS if needed.

If your install will support browser multipart uploads, treat the CORS step as part of setup, not as a later optional extra.

## Important habits

- keep non-Fyuhls bucket rules in mind before making CORS changes
- verify the bucket name and public URL logic before using the node in production
- test a real upload and download, not just the connection test
- test one upload larger than a single multipart chunk when browser multipart uploads matter

## Why this matters

Multipart uploads, direct browser transfers, and cross-origin download behavior can fail for reasons that look like generic network issues when the real problem is provider CORS or bucket config.

## Common failure patterns

If B2 looks broken, the usual causes are:

- wrong key ID or application key
- bucket mismatch
- missing or incomplete bucket CORS
- a public URL assumption that does not match the actual delivery model

If the connection test passes but browser uploads still fail, focus on CORS and exposed `ETag` behavior before you blame fyuhls itself.

## Related pages

- [Storage Nodes](Storage-Nodes)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Public API](Public-API)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
