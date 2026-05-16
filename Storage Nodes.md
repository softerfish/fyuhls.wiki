# Storage Nodes

Storage Nodes control where files live and how fyuhls delivers them.

Use this page together with:

- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Scaling Guide](Scaling-Guide)
- [System Status and Diagnostics](System-Status-and-Diagnostics)

## Supported patterns

- local filesystem storage
- object storage style backends including Cloudflare R2, Backblaze B2, Wasabi, and generic S3-compatible providers
- multiple active or read-only nodes

## Delivery methods

- `php`
- `nginx`
- `apache`
- `litespeed`

What they mean:

- `php`: fyuhls authorizes and serves through the app path
- `nginx`: fyuhls authorizes, then Nginx serves the file
- `apache`: fyuhls authorizes, then Apache handoff serves the file
- `litespeed`: fyuhls authorizes, then LiteSpeed handoff serves the file

One important operator distinction:

- local filesystem nodes can use true handoff with the web server
- remote object-storage nodes may fall back to streamed delivery or app-managed tests even when a handoff-style delivery method is selected

## Operational rules

- use `read-only` before retiring a node
- test one real download after changing delivery mode
- treat path, bucket, and public URL changes as real infrastructure edits
- migrate in batches, not one huge blind move
- keep one working node path simple before layering on more advanced delivery choices

## What the Storage page now helps with

The main Storage tab in Config Hub is the control surface for:

- node inventory and status
- capacity overview
- node connection testing
- add-node and edit-node entry points
- migration entry points

For Backblaze B2 specifically, the add and edit pages also include:

- bucket discovery
- bucket auto-fill helpers
- **Apply Fyuhls CORS** automation for browser-upload CORS rules

## Delivery and payout nuance

For standard files:

- Nginx can support threshold-based PPD verification when the completion-log pipeline is wired
- Apache and LiteSpeed handoff may still fall back to app-controlled delivery when percent-based verification is required

## Recent notes

- storage path and provider safety checks are stricter
- file-server delivery tests are more tolerant of mixed config shapes in the admin UI and storage helpers
- extra `storage/.htaccess` defense-in-depth was added
- download delivery diagnostics in System Status are more useful for understanding CDN, signed-origin, and app-controlled mixes

## Delivery test nuance

Do not read every delivery test result the same way:

- local storage plus Nginx can verify real Nginx handoff behavior
- remote object storage plus Nginx may still use a fallback streamed test path
- remote object storage plus Apache or LiteSpeed should be treated carefully because true filesystem handoff only makes sense when the file exists on a local path the web server can read

If a node is Wasabi, B2, R2, or generic S3, always follow the delivery test with one real upload and one real download through the live app.

## Recommended workflow for a new node

1. Add the node.
2. Test connection.
3. Validate the delivery method.
4. Upload one small file.
5. Download that file through the live app.
6. Only then send production traffic to it.

If the node is B2, Wasabi, R2, or generic S3-compatible storage, also verify:

- browser upload CORS
- exposed `ETag` behavior
- one real multipart browser upload larger than a single chunk

## Migration habits

- keep source and destination selected between repeated batches when moving lots of files
- verify one migrated file end-to-end before running another batch
- if deduplicated stored objects are in play, use the stored-files admin tools to understand object reuse before aggressive cleanup

## Caution on edit vs migrate

Do not treat an edit to bucket, path, or public URL as a cosmetic change on a live node. If existing files already depend on that location, use the migration workflow instead of silently re-pointing the node.

## Related pages

- [Local Storage](Local-Storage)
- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Scaling Guide](Scaling-Guide)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
