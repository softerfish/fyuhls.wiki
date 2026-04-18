# Local Storage

Use local storage when files should live directly on the same server or filesystem path the app controls.

## Good fit

- single-server installs
- simple deployments
- operators who want direct filesystem visibility
- installs using Nginx, Apache, or LiteSpeed handoff against local paths

## Setup flow

1. Open Storage Nodes.
2. Add a local node.
3. Set the storage path carefully.
4. Choose the delivery method.
5. Test the node.
6. Upload and download a real file.

## Important habits

- keep the storage path outside public browsing paths unless the delivery method explicitly expects a served path
- verify PHP and web-server permissions before blaming the app
- treat delivery-method changes as infrastructure changes, not cosmetic edits

## Best with

- [Nginx Setup](Nginx-Setup)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Storage Nodes](Storage-Nodes)
