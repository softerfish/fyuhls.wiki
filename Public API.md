# Public API

fyuhls exposes a token-based API for file automation, metadata, folder work, remote imports, and account-side stats.

Use it for uploader tools, desktop clients, automation scripts, and controlled integrations.

## Core API model

The modern API flow is:

- the user signs in normally
- the user creates a personal API token from `/settings`
- the client uses that token with only the scopes it actually needs

Clients should not use:

- browser cookies
- the account password

## Current token scopes

The current user-facing scope picker supports:

- `files.upload`
- `files.read`
- `files.write`
- `stats.read`
- `remote.upload`

Use them like this:

- `files.upload` for uploader tools and multipart session work
- `files.read` for file listings, folder listings, metadata, and download-link generation
- `files.write` for file edits, folder creation, and other write operations
- `stats.read` for rewards and payout stats
- `remote.upload` for remote URL import flows

## What the API can do

Depending on scopes, clients can work with:

- direct uploads
- multipart uploads
- remote URL imports
- file metadata
- folder creation and listing
- owner-scoped file and folder actions
- stats and rewards data

## Upload behavior

fyuhls supports more than one upload path, so clients should not hardcode one delivery assumption.

Install behavior can vary based on:

- local storage vs object storage
- direct-to-storage multipart vs app-routed parts
- deduplication short-circuit behavior
- delivery and completion settings

That means the right client posture is:

- follow the returned API contract
- do not assume a fixed backend shape

## Multipart uploads

Multipart clients should be aware of both patterns:

- signed part URLs
- app-routed part uploads

The direct app-routed route is:

- `POST /api/v1/uploads/sessions/{id}/parts/upload/{part}`

This matters for installs that are not using direct object-storage part uploads.

## Remote URL imports

Remote imports are now part of the normal public product shape, not a fringe workflow.

Use `remote.upload` when you want an uploader or automation tool to:

- submit external file URLs
- let the server fetch the object
- keep the work inside the user's account

If remote imports look stuck, check the live site's background-task and download settings before blaming the client.

## Read and write expectations

File and folder responses are owner-scoped.

That means clients should expect:

- only the authenticated user's account data
- file metadata shaped around the current product fields
- temporary download-link logic where appropriate

Signed or generated download links should be treated as opaque and temporary.

## Stats and rewards

`stats.read` exists for tools that need access to:

- rewards totals
- payout-facing state
- account-side performance summary

Keep that scope separate from upload scopes unless the client really needs both.

## Best practice

- keep tokens scoped narrowly
- rotate tokens if a tool or machine is retired
- build against the current contract rather than assumed storage internals
- document exactly which scopes your integration needs

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Storage Nodes](Storage-Nodes)
- [Creator Rewards](Creator-Rewards)
