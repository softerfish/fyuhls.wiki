# Public API

fyuhls exposes a token-based API for uploads, metadata, and download-link workflows.

## Core ideas

- create API tokens with explicit scopes
- treat signed download links as opaque and temporary
- expect delivery mode to vary by policy and storage backend

## Current API behavior to remember

- file metadata now includes share-field style data aligned with the public download page
- signed links include expiry information
- clients should not assume a fixed transport mode like PHP-only or CDN-only

## Best practice

- build against the API contract, not an assumed delivery backend
- use managed uploads and multipart flows for large files
- keep tokens scoped narrowly

## Related pages

- [Uploads and Downloads](Uploads-and-Downloads)
- [Storage Nodes](Storage-Nodes)
