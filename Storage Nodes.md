# Storage Nodes

Storage Nodes control where files live and how fyuhls delivers them.

## Supported patterns

- local filesystem storage
- object storage style backends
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

## Operational rules

- use `read-only` before retiring a node
- test one real download after changing delivery mode
- treat path, bucket, and public URL changes as real infrastructure edits
- migrate in batches, not one huge blind move

## Delivery and payout nuance

For standard files:

- Nginx can support threshold-based PPD verification when the completion-log pipeline is wired
- Apache and LiteSpeed handoff may still fall back to app-controlled delivery when percent-based verification is required

## v0.1.2 notes

- storage path and provider safety checks are stricter
- extra `storage/.htaccess` defense-in-depth was added
- download delivery diagnostics in System Status are more useful for understanding CDN, signed-origin, and app-controlled mixes

## Recommended workflow for a new node

1. Add the node.
2. Test connection.
3. Validate the delivery method.
4. Upload one small file.
5. Download that file through the live app.
6. Only then send production traffic to it.

## Migration habits

- keep source and destination selected between repeated batches when moving lots of files
- verify one migrated file end-to-end before running another batch
- if deduplicated stored objects are in play, use the stored-files admin tools to understand object reuse before aggressive cleanup
