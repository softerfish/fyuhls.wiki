# File Manager Guide

The file manager is the main account workspace for normal users.

It is where they:

- upload files
- create folders
- search and filter their library
- manage sharing and visibility
- use Trash
- review admin-removed file history

For operators, it is one of the most important user-facing pages to understand because many support conversations start there.

## Main account areas around it

The file manager now sits inside a cleaner account shell that also links to:

- Settings
- Creator Rewards
- Notifications
- Tickets
- Trash
- Promotions when bonus offers are active or visible

That means file issues often overlap with account settings, ticket support, or reward state.

## What the workspace is for

Use the main workspace to:

- upload files and folders
- create folders
- move or copy items
- generate links
- switch between grid and list views
- search and filter content
- open sharing actions
- review storage and bandwidth state

## Main areas of the page

### Sidebar

The sidebar is the account navigation layer.

Depending on site configuration and account state, it can include:

- All Files
- Recent
- Shared
- Trash
- Notifications
- Tickets
- Creator Rewards
- Payments
- Settings

It can also show quota and plan context such as:

- storage usage
- daily bandwidth state
- current package or upgrade paths

### Workspace header

The top workspace header is there to orient the user quickly.

It can surface:

- current view name
- quick actions
- summary counts
- latest upload context

Treat it as the "where am I and what can I do next" area.

### Upload area

The upload area supports the fast everyday path:

- Upload Files
- Remote URL
- New Folder

The drag-and-drop target can be expanded when the user wants a larger drop surface.

### Filters and search

The filter area is there for large libraries.

Users can narrow by:

- type
- visibility
- status
- search text
- sort order

The goal is fast recovery of the right file, not browsing the whole account every time.

If a user says "it disappeared," the answer is often filters, folders, trash, or admin removal history rather than real data loss.

### File list or grid

The actual file library can be read as:

- a denser list
- or a more visual grid

Use list view when filenames and metadata matter more than previews.

## Upload behavior

What users actually experience depends on:

- package limits
- upload settings
- storage backend
- browser or network conditions

fyuhls can support:

- normal browser uploads
- multipart direct-to-storage uploads
- remote URL imports

If uploads stall or fail, check:

- package limits
- storage health
- object-storage CORS if applicable
- cron and background tasks
- System Status upload diagnostics

## Move, copy, and folder behavior

Users can typically:

- create folders
- rename folders
- move files into folders
- move folders into other folders
- copy files
- generate plain, HTML, or BBCode links for sharing
- send items to Trash

If a user says something vanished, confirm whether they:

- moved it
- copied it somewhere else
- filtered it out of view
- or sent it to Trash

## Trash vs admin-removed history

This distinction matters now.

### Trash

Trash is the user-controlled soft-delete area.

Use it for:

- items the user deleted
- restore actions
- empty-trash cleanup

### Admin Removed File History

Below Trash, the account now has a separate paginated history for staff removals such as:

- abuse actions
- DMCA removals
- moderation actions

This history is not the same thing as recoverable Trash.

Use it when a user says:

- "I did not delete this"
- "A file disappeared after a complaint"
- "Support said a file was removed by staff"

## Sharing and visibility

Depending on package permissions and current file state, users may be able to:

- copy public links
- switch between public and private
- copy eligible public files into their own account
- use the public Link Checker workflow
- use bulk link-generation flows for forum or site posting

If a sharing action does not behave as expected, check:

- package entitlements
- whether the file is still processing
- current visibility state

## Quota indicators

The file manager can surface:

- storage usage
- bandwidth usage
- warning states near a limit

If uploads stop working, quota is one of the first things to verify.

For creator-focused installs, file activity in the manager can also overlap with:

- which files are being promoted
- which files are earning
- whether a user is looking at a deleted or staff-removed file instead of an active one

## Common support questions

### "My file is missing"

Check:

- search
- filters
- current folder
- Trash
- Admin Removed File History

### "I cannot upload"

Check:

- package limits
- storage quota
- storage backend health
- upload diagnostics
- background job health

### "I cannot restore a file"

Check:

- whether it is in Trash
- whether it was actually admin-removed
- whether the current view is filtered

## Good operator habit

- learn the file manager before trying to troubleshoot user complaints
- check Trash first for missing-file reports
- check Admin Removed File History next if the user insists they did not delete it
- separate UI confusion from storage, package, or cron failure

## Related pages

- [Packages](Packages)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Link Checker](Link-Checker)
- [Rewards and Withdrawals](Rewards-and-Withdrawals)
- [Tickets](Tickets)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
