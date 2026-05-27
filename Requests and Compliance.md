# Requests and Compliance

Requests is the shared admin queue for:

- support tickets
- contact messages
- abuse reports
- DMCA notices

It is no longer just a small compliance inbox. Treat it as the main staff queue for inbound support and moderation work.

## What belongs here

Use Requests when you need to:

- reply to a support ticket
- answer a contact request
- review an abuse complaint
- process a DMCA notice
- leave staff notes on a queue item
- assign or hide sensitive ticket work where your role permits it
- change queue status after real review work

## Main queue views

The exact filters can change as the page evolves, but the core mental model is:

- open work
- archived or closed work
- request type filters
- status filters
- text search
- stale or aging review signals
- hidden or assignment-aware views for sensitive ticket workflows

Use type first, then status, then search if you are narrowing a large queue.

## Queue item behavior

Each item expands into a full working surface with:

- summary details
- message or request body
- staff activity
- notes
- replies where allowed
- status controls
- DMCA processing tools where applicable

The page is meant to keep the real work attached to the record instead of scattering it into email threads or off-page notes.

## Support tickets

Support tickets now live in this queue alongside the older request types.

Important behavior:

- users access their own ticket history from `/tickets`
- staff handle replies and internal notes here
- internal notes stay hidden from the user side
- waiting-on-user and staff-reply state is part of the ticket workflow
- hidden-ticket visibility and reassignment are supposed to stay permission-aware

Use support tickets for account, upload, payout, and file-access issues that need conversation, not just one-way review.

This matters because the Requests inbox is now a shared working queue, not a compliance-only corner of the admin.

For more detail, see [Tickets](Tickets).

## Contact requests

Contact requests are the lightest queue type.

Typical flow:

1. open the request
2. read the context
3. reply if needed
4. close it when the exchange is complete

Do not over-process simple contact items. The goal is fast resolution, not extra queue movement.

## Abuse reports

Abuse reports are for trust and moderation review.

Use them to:

- inspect the reported file or link
- confirm whether the complaint is actionable
- leave staff notes for repeat actors or edge cases
- record whether action was taken or dismissed

If a file is removed through abuse action, the user-side deleted history should show it as an admin removal.

If abuse volume starts rising alongside rewards or remote-upload complaints, cross-check broader platform health before treating every case as isolated bad luck.

When one abuse case looks like part of a larger pattern, jump into the deeper investigation pages instead of treating the queue row as the whole story.

## DMCA notices

DMCA requests now support inline file-removal handling from inside the queue item.

That workflow can:

- normalize submitted URLs
- match them to local files
- show which matches are actionable
- process selected matches or all valid matches
- append the removal event back into the same request activity stream

Recommended flow:

1. review the notice
2. verify the links
3. process file removals
4. leave an internal note if anything was skipped or manually reviewed
5. update status after the actual removal work is complete

The important operator habit is to keep the legal review, the file action, and the request record attached to the same item instead of splitting them across notes and ad hoc cleanup.

## Status handling

Statuses vary by queue type, but the operating rule is the same:

- do not change status just because the record was opened
- change it after the real review or reply step happened

That keeps archive, stale-state, and count views meaningful.

## Staff notes

Use notes for:

- handoff context
- moderation reasoning
- skipped-link explanations
- follow-up reminders

Keep notes short and factual. They are for staff continuity, not customer-facing language.

## Security and hardening

Public Contact, Abuse, DMCA, and support flows depend on:

- rate limits
- captcha placement
- ticket and queue settings
- healthy email delivery

Those controls live across:

- [Config Hub Reference](Config-Hub-Reference)
- [Tickets](Tickets)
- [Email and SMTP](Email-and-SMTP)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
- [Investigations](Investigations)

## Good operator flow

1. filter by type
2. read the full item before acting
3. add a note if the case is sensitive or non-obvious
4. perform the actual reply or moderation step
5. update status last

## Related pages

- [Tickets](Tickets)
- [Config Hub Reference](Config-Hub-Reference)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
- [Investigations](Investigations)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Support Center and Support Bundles](Support-Center-and-Support-Bundles)
