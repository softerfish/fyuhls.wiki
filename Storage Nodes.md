# storage nodes guide

This guide covers storage planning, node setup, delivery choices, and file migration.

## supported storage types

fyuhls supports:

- local storage
- Cloudflare R2
- Backblaze B2
- Wasabi
- generic S3-compatible providers

## add a new node

1. Open `Admin > Config Hub > Storage`.
2. Click `Add Node`.
3. Select the storage type.
4. Fill in the credentials or local path.
5. Save.
6. Test the node before using it for real uploads.

## node states

### active

- accepts new uploads
- serves existing files

### read-only

- stops new uploads
- keeps old files downloadable
- useful during migration or retirement

### disabled

- removes the node from normal use
- use carefully on nodes that still hold files

## local storage checklist

1. use a writable path
2. keep it outside the web root when possible
3. verify the PHP process can read and write it
4. test one upload and one download

## object-storage checklist

1. confirm the bucket exists
2. confirm the key has the right access
3. confirm the endpoint matches the provider region
4. confirm CORS is configured for browser multipart uploads
5. test one upload and one download

## multipart upload requirements

Browser multipart uploads require the bucket to trust your site origin.

The bucket should allow:

- `PUT`
- `GET`
- `HEAD`

And expose:

- `ETag`

If the bucket CORS is wrong, uploads fail even if the credentials are correct.

## delivery planning

Common delivery strategies include:

- app-controlled PHP
- Nginx-assisted delivery
- Apache-assisted delivery
- LiteSpeed-assisted delivery
- direct object-storage delivery when allowed

Speed, reward verification, and filename behavior can all affect the final path.

## migrating files safely

1. validate the destination node first
2. start with a small batch
3. verify migrated files download correctly
4. watch System Status and logs during the run
5. keep the source node read-only before disabling it entirely
