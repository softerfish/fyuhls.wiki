# Link Checker

Link Checker is the public tool for validating file links in bulk.

It is useful for users who need to confirm whether public file links are still active without opening each one manually.

## What it does

The checker can:

- accept multiple file links
- validate whether each link resolves cleanly
- report the current result back in one pass

On installs where the feature is enabled, it can also allow **Copy To Account** for eligible public files.

## Why it matters operationally

This tool can reduce:

- repeated manual link checks
- support questions about dead public files
- friction for users who want to save public files into their own account without re-uploading them

## Admin controls

Link Checker now has its own Config Hub area for:

- enable or disable state
- maximum links per check
- rate limits per IP
- whether **Copy To Account** is allowed

Because it is public-facing, test the guest flow after changing it.

## Copy To Account

If enabled, Copy To Account lets an eligible user save a checked public file into their own library.

Important point:

- this is not the same thing as a fresh upload
- it depends on the current site rules and the file being eligible for the action

If users expect this option and cannot see it, check the Link Checker settings first.

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [File Manager Guide](File-Manager-Guide)
- [Uploads and Downloads](Uploads-and-Downloads)
