# Cloudflare R2 Setup

Use this page when fyuhls will store files on Cloudflare R2.

Use it together with:

- [Storage Nodes](Storage-Nodes)
- [Cloudflare Setup](Cloudflare-Setup)
- [Scaling Guide](Scaling-Guide)

## What to prepare

- R2 bucket
- access key ID
- secret access key
- account ID
- bucket name
- public URL or delivery strategy if you plan to expose public objects directly

## In fyuhls

1. Open Storage Nodes.
2. Add an R2-backed node.
3. Enter the bucket and credentials carefully.
4. Test the connection.
5. Confirm the endpoint and public URL behavior match your intended delivery path.

If browser multipart uploads matter for your install, also verify the bucket CORS policy before calling the setup complete.

## Important habits

- align CORS with your real site origin
- keep public and private object strategies clear in your head before testing downloads
- if you use CDN-like public delivery, confirm the base URL and file visibility model together
- test one real browser upload and one real public download after the connection test succeeds

## Why this matters

R2 setups can look like generic upload or download bugs when the real cause is:

- CORS mismatch
- wrong account or bucket details
- public URL mismatch
- assuming public object behavior for files that still need app-controlled or signed-origin delivery

## Scaling note

R2 is often a strong fit when you want Fyuhls to approve the request and then let storage or a CDN-like path do more of the transfer work.

That does not mean every file should bypass tighter app involvement. Rewards verification, package rules, and file visibility can still keep Fyuhls in the loop longer.

## Related pages

- [Storage Nodes](Storage-Nodes)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Public API](Public-API)
- [Cloudflare Setup](Cloudflare-Setup)
- [Scaling Guide](Scaling-Guide)
