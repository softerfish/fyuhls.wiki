# S3 Compatible Setup

Use this page for object-storage providers that work through an S3-compatible API but are not covered by the dedicated Wasabi, R2, or Backblaze guides.

Use it when the provider speaks "S3 enough" for fyuhls, but still has its own endpoint, region, CORS, or path-style quirks.

## Typical examples

- MinIO
- third-party S3 clones
- self-hosted or regional object-storage services with S3-compatible auth and endpoints

## What to prepare

- endpoint
- bucket name
- access key
- secret key
- region if required by the provider

## In fyuhls

1. Add an S3-compatible storage node.
2. Enter the endpoint, bucket, and credentials carefully.
3. Test the connection.
4. Validate the public URL or delivery path if your setup needs one.
5. Test one real upload and one real download before calling it production-ready.

## Important habits

- do not assume every S3 clone behaves exactly like AWS S3
- verify path-style vs host-style behavior if the provider is picky
- test real upload and download behavior, not just connection success
- confirm browser CORS separately if you plan to use direct upload flows
- check whether the provider returns the ETag and multipart behavior fyuhls expects for browser uploads

## Common failure patterns

Most S3-compatible problems turn out to be one of these:

- wrong endpoint
- wrong region behavior
- path-style vs host-style mismatch
- missing browser CORS
- a public URL that does not actually match the stored object path

## Related pages

- [Storage Nodes](Storage-Nodes)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Public API](Public-API)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
