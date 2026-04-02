# public api guide

This file mirrors the current public API direction used by fyuhls.

## auth model

Supported headers:

- `Authorization: Bearer ...`
- `X-API-Token: ...`

## current token scopes

- `files.upload`
- `files.read`

## what the api supports

The current `/api/v1/` API supports:

- multipart upload session creation
- managed upload shortcuts
- upload-session inspection for resume
- part signing
- part reporting
- upload completion
- upload abort
- owner-scoped file metadata
- application-controlled download-link generation

## upload model

The intended model is:

1. create a session
2. sign part URLs
3. upload parts directly to storage
4. report part completion
5. complete the upload

## idempotency

Upload creation and completion support idempotency keys:

- `Idempotency-Key`
- `X-Idempotency-Key`

## download model

Downloads remain application-controlled.

fyuhls still decides the final delivery path based on:

- site configuration
- package rules
- storage provider
- reward-proof requirements

## production advice

1. use API tokens instead of browser cookies in external tools
2. send idempotency keys on create and complete
3. configure object-storage CORS correctly for multipart uploads
4. treat returned download links as short-lived and opaque
5. persist upload session IDs so clients can resume large uploads
