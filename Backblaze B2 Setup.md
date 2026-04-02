# backblaze b2 setup guide

This guide walks through the exact steps to connect Backblaze B2 to fyuhls and get large browser uploads and reliable downloads working.

## what this guide covers

- creating the B2 bucket
- creating the B2 app key
- finding the correct region and endpoint
- filling in the fyuhls add and edit server forms
- fixing bucket CORS for large browser multipart uploads
- validating the finished upload and download path

## before you start

You will need:

1. a Backblaze B2 account
2. access to the Backblaze bucket settings
3. access to the fyuhls admin area
4. your exact fyuhls site origin

Examples:

- `https://privacyglance.com`
- `https://www.privacyglance.com`

Use the exact origin your users upload from.

## step 1: create the b2 bucket

1. Log in to Backblaze.
2. Open `Buckets`.
3. Click `Create a Bucket`.
4. Enter a globally unique bucket name.
5. Choose the bucket type.

Recommended:

- use `Private` for most fyuhls installs
- set the lifecycle to `Keep only the last version of the file`

Why:

- fyuhls dedup still works normally because it is handled by fyuhls database records and stored-file reference counts
- this lifecycle setting keeps the B2 bucket view cleaner after deletes
- if you use `Keep all versions of the file`, B2 can show older file versions plus `hidden` markers after deletes, which makes it look like fyuhls did not really remove the object

In Backblaze, click:

1. `Buckets`
2. your bucket name
3. `Lifecycle Settings`
4. `Keep only the last version of the file`
5. `Update Bucket`

That is the recommended lifecycle choice for Fyuhls.

## step 2: find the b2 region

The region is the middle section of the B2 S3 endpoint.

Example:

- `s3.us-east-005.backblazeb2.com` -> `us-east-005`

## step 3: create a dedicated b2 app key

1. Open `App Keys`.
2. Create a new key for fyuhls.
3. Restrict the key to the bucket if you want tighter control.
4. Copy:
   - `keyID`
   - `applicationKey`

Important:

- Backblaze only shows the `applicationKey` once

## step 4: fill in the fyuhls add b2 server page

Go to:

- `Admin > Storage > Add Server > Backblaze B2`

Fill in:

- friendly server name
- status
- bucket name
- region
- key ID
- application key
- endpoint host or URL

Then use the built-in helper:

1. paste the key ID and application key
2. click `Load My B2 Buckets`
3. choose the bucket if needed
4. let fyuhls auto-fill region and endpoint if available
5. click `Apply Fyuhls CORS` if you want fyuhls to write the recommended browser-upload rule
6. click `Verify & Connect Server`

## step 5: edit an existing b2 node safely

1. confirm the bucket name still matches the right bucket
2. confirm the region still matches the endpoint
3. if you rotated the secret in Backblaze, paste the new one here
4. if you want to use bucket reload or CORS apply on the edit page, re-enter the current application key first
5. leave the secret blank only if you want to keep the existing saved value

## step 6: understand how fyuhls uploads to b2

For large object-storage uploads, fyuhls uses direct browser multipart upload:

1. the browser asks fyuhls to create an upload session
2. fyuhls signs the part URLs
3. the browser uploads each part directly to B2
4. fyuhls records the uploaded parts
5. fyuhls finalizes the upload and creates the file record

## step 7: fix bucket cors for large uploads

Large browser uploads to B2 need bucket CORS that:

- allows your exact site origin
- allows `PUT`, `GET`, and `HEAD`
- exposes `ETag`

If Backblaze says there are custom rules in place, the simple UI is not the source of truth for that bucket anymore.

## step 8: validate the finished b2 setup

After saving the node:

1. upload one real file from the same public hostname your users will use
2. test one download
3. if uploads fail with preflight errors, re-run `Apply Fyuhls CORS` and verify the exact origin again
4. if downloads are direct, verify the filename behavior is acceptable for your chosen delivery mode
5. if deletes seem to leave files behind in the B2 bucket browser, confirm the bucket lifecycle is set to `Keep only the last version of the file` instead of `Keep all versions of the file`
