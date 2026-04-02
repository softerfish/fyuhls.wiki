# nginx setup

Use this guide when you are intentionally running Fyuhls on your own Nginx stack instead of a standard shared-host Apache or LiteSpeed environment.

## when nginx is a good fit

- you control the server yourself
- you want `X-Accel-Redirect` for local-file delivery
- you want a dedicated completion log for payout-proof or download reconciliation work

## when nginx is not required

- shared hosting
- cPanel or DirectAdmin installs that already work on Apache or LiteSpeed
- object-storage setups where direct signed delivery is doing the heavy lifting

## recommended model

For local-file delivery:

1. PHP authorizes the request.
2. Nginx serves the protected file with `X-Accel-Redirect`.
3. Nginx writes the completion log entry.
4. Fyuhls cron reconciles the final download facts.

For object storage:

- prefer signed origin delivery or CDN-backed delivery
- do not force PHP into the bulk-transfer path unless package or proof rules require it

## baseline checklist

1. point the web root at `public/`
2. confirm PHP-FPM is working
3. confirm clean URLs route to `index.php`
4. configure the protected internal downloads location
5. configure the completion log if you rely on download verification
6. run a real upload and download test before launch

## common mistakes

- pointing the web root at the project root instead of `public/`
- exposing `storage/`, `src/`, or `config/`
- enabling an internal handoff path for object storage keys that are not real filesystem paths
- forgetting the cron reader for the completion log

## troubleshooting

### downloads start but payouts or completion rules do not reconcile

- confirm the Nginx completion log path is correct
- confirm cron is running every minute
- confirm Fyuhls is reading the same log file Nginx is writing

### downloads fail under handoff mode

- confirm the protected alias path points at the actual local upload directory
- confirm the file server is using a local filesystem path, not an object-storage key

### no benefit over php

- Nginx handoff mainly helps local-file delivery
- if the file lives in object storage, the better path is usually signed direct delivery, not PHP plus Nginx plus storage relay
