# Public API

fyuhls exposes a token-based public API for uploads, file and folder automation, remote imports, and account-side rewards or payout stats.

Use it for:

- uploader tools
- desktop clients
- automation scripts
- internal helper apps
- controlled third-party integrations

If you want the in-product reference with examples, scopes, and endpoint behavior, also use the live `/api` page on the site itself.

## Core API model

The modern API flow is:

1. the user signs in normally
2. the user creates a personal API token from `/settings`
3. the client uses that token with only the scopes it actually needs

Clients should not use:

- browser cookies in third-party tools
- the account password

Supported auth headers:

```http
Authorization: Bearer fyu_your_token_here
X-API-Token: fyu_your_token_here
```

## Current token scopes

The current user-facing scope picker supports:

- `files.upload`
- `files.read`
- `files.write`
- `stats.read`
- `remote.upload`

Use them like this:

- `files.upload` for multipart session creation, part signing, part upload or reporting, completion, and abort
- `files.read` for file listings, folder listings, metadata, bulk links, and application-signed download links
- `files.write` for folder creation plus file or folder rename, move, copy, and delete actions
- `stats.read` for earnings summaries, day-by-day earnings totals, payout balance, and recent payout requests
- `remote.upload` for remote URL import creation, status checks, and cancellation

## What the API can do

Depending on scopes, clients can work with:

- multipart uploads
- managed upload shortcuts
- remote URL imports
- file metadata
- file and folder organization
- bulk link generation
- rewards and payout stats

The API is account-scoped. Uploads, quotas, folders, visibility rules, package limits, and rewards data all run in the authenticated user's context.

## OpenAPI discovery

OpenAPI discovery is available at:

- `GET /api/v1/openapi.json`

Use it when a client wants to generate request wrappers or inspect the published contract automatically.

## Upload behavior

fyuhls supports more than one upload path, so clients should not hardcode one backend assumption.

Install behavior can vary based on:

- local storage vs object storage
- direct-to-storage multipart vs app-routed parts
- deduplication short-circuit behavior
- delivery and completion settings

That means the right client posture is:

- follow the returned API contract
- do not assume a fixed storage backend shape

## Endpoint map

Current public API endpoints include:

- `GET /api/v1/openapi.json` - fetch the OpenAPI description
- `POST /api/v1/uploads/sessions` - create a multipart upload session
- `POST /api/v1/uploads/managed` - create a session and return signed part URLs in one call
- `GET /api/v1/uploads/sessions/{id}` - inspect an upload session for resume or retry
- `POST /api/v1/uploads/sessions/{id}/parts/upload/{part}` - upload a part through the application when that backend supports app-routed multipart uploads
- `POST /api/v1/uploads/sessions/{id}/parts/sign` - request signed upload URLs for one or more parts
- `POST /api/v1/uploads/sessions/{id}/parts/report` - report a completed part and its ETag
- `POST /api/v1/uploads/sessions/{id}/complete` - finalize the multipart upload and create the file record
- `POST /api/v1/uploads/sessions/{id}/abort` - abort the multipart upload and release reservation state
- `GET /api/v1/files/{id}` - read owner-scoped file metadata
- `GET /api/v1/downloads/{id}/link` - request an application-signed download link
- `GET /api/v1/files` - list files in the authenticated account
- `GET /api/v1/folders` - list folders in the authenticated account
- `POST /api/v1/folders` - create a folder
- `POST /api/v1/files/{id}/rename` - rename a file
- `POST /api/v1/folders/{id}/rename` - rename a folder
- `POST /api/v1/items/move` - move selected files or folders
- `POST /api/v1/items/copy` - copy files or clone folder structure
- `POST /api/v1/items/delete` - move selected files or folders to trash
- `POST /api/v1/bulk-links` - generate plain, HTML, or BBCode links
- `GET /api/v1/earnings/stats` - read earnings grouped by status and day
- `GET /api/v1/payouts` - read payout balance and recent withdrawal requests
- `POST /api/v1/remote-uploads` - create a remote URL upload job
- `GET /api/v1/remote-uploads/{id}` - inspect a remote URL upload job
- `POST /api/v1/remote-uploads/{id}/cancel` - cancel a pending or processing remote upload job

## Multipart uploads

Multipart clients should be aware of both patterns:

- signed part URLs
- app-routed part uploads

The direct app-routed route is:

- `POST /api/v1/uploads/sessions/{id}/parts/upload/{part}`

This matters for installs that are not using direct object-storage part uploads.

The normal flow is:

1. create a session
2. request signed URLs for the needed parts
3. upload those parts
4. report the completed parts
5. call `/complete`

## Managed upload shortcut

`POST /api/v1/uploads/managed` is the easiest starting point for desktop tools.

It creates the session and returns signed part URLs in one call. It can also short-circuit when deduplication means the upload does not need to transfer the file bytes again.

## Idempotency and safe retries

Upload session creation and upload completion accept:

- `Idempotency-Key`
- `X-Idempotency-Key`

Use them so clients can retry safely after timeouts or uncertain network failures.

Current behavior:

- same key + same payload: completed response is replayed
- same key while still processing: `409`
- same key + different payload: rejected

## Resume interrupted uploads

Clients should persist the upload session ID locally.

If an upload is interrupted:

1. call `GET /api/v1/uploads/sessions/{id}`
2. inspect the returned state
3. request fresh signed URLs only for the missing parts
4. upload those parts
5. complete the upload

Do not assume an old signed part URL is still valid after a restart or delay.

## Remote URL imports

Remote imports are part of the normal public product shape, not a fringe workflow.

Use `remote.upload` when a tool should:

- submit an external file URL
- let the server fetch the object
- keep the work inside the user's account

If remote imports look stuck, check the live site's cron health, package rules, and download settings before blaming the client.

## Files, folders, and download links

File and folder responses are owner-scoped.

That means clients should expect:

- only the authenticated user's account data
- file metadata shaped around current product fields
- short-lived application-controlled download links

Generated or signed download links should be treated as:

- opaque
- temporary
- controlled by site policy rather than by the client

## Stats and rewards

`stats.read` exists for tools that need access to:

- rewards grouped by status
- day-by-day earnings summaries
- payout balance
- recent withdrawal request history

Keep that scope separate from upload scopes unless the integration really needs both.

## Best practice

- keep tokens scoped narrowly
- rotate tokens when a tool or machine is retired
- use API tokens instead of browser cookies in external tools
- send idempotency keys on create and complete upload steps
- expose `ETag` in bucket CORS when using multipart uploads against object storage
- treat download links as opaque and temporary
- persist upload session IDs locally for resume support
- test the full flow against the real storage backend before sending production traffic

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Storage Nodes](Storage-Nodes)
- [Creator Rewards](Creator-Rewards)
