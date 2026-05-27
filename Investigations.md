# Investigations

Investigations are the deep-review pages for staff who need more context than the normal **Users** or **Files** screens provide.

Use them when you need to answer questions like:

- is this uploader showing a broader suspicious pattern
- is this file tied to a bigger moderation issue
- does a rewards-fraud case need more context before action
- who changed something recently around this account or asset

## Access and intent

These pages are protected behind the staff capability:

- `investigations.view`

They are meant for investigation and evidence gathering, not for doing every action directly on the same screen.

Use the investigation pages to understand the case first, then jump to the normal action page when you are ready to:

- moderate a file
- edit a user
- review reward decisions
- handle a request or takedown

## Main investigation pages

Current routes:

- `/admin/investigations/uploader/{id}`
- `/admin/investigations/file/{id}`

## Uploader investigation

Use uploader investigation when the question is about the person or account pattern, not just one file.

It is useful for:

- repeated suspicious uploads
- reward-risk patterns
- account-level moderation context
- package or activity checks before escalation

Typical page context includes:

- account snapshot
- package and status context
- related file activity
- rewards-adjacent signals
- recent staff or moderation context

## File investigation

Use file investigation when one asset needs a full history check.

It is useful for:

- delivery or storage confusion
- ownership checks
- moderation review
- reward-session context tied to a specific file

Typical page context includes:

- file identity and metadata
- storage placement
- delivery context
- related uploader context
- links back to the wider uploader investigation if the issue is broader than one record

## How investigations fit with other admin areas

Investigations work best as a bridge between other operational pages.

Common jumps:

- **Files** when you already know you need a file action
- **Users** when you need package, role, credit, or account-status changes
- **Rewards Fraud** when the actual decision is about held or suspicious earnings
- **Requests** when the investigation came from abuse, DMCA, or support work
- **Staff Activity** when you need to trace prior admin actions around the case

## Best practices

- use investigations to gather context first
- keep the final action on the page that normally owns that workflow
- avoid making assumptions from one signal alone
- leave staff notes on the queue or action page if the case needs handoff
- treat file-level anomalies and uploader-level anomalies differently

## Related pages

- [Users](Users)
- [File Manager Guide](File-Manager-Guide)
- [Requests and Compliance](Requests-and-Compliance)
- [Rewards Fraud](Rewards-Fraud)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
