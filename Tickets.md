# Tickets

Tickets is the shared support conversation system for fyuhls.

It spans both:

- the user-facing `/tickets` account area
- the admin-side Requests queue

## What tickets are for

Use tickets for issues that need back-and-forth support, such as:

- upload failures
- download issues
- payout questions
- account-access problems
- file-availability questions

Tickets are better than one-off contact messages when the issue needs a real thread.

## User-side behavior

Users can:

- open a new support ticket
- read previous replies
- add follow-up replies
- see status and conversation history

They cannot see internal staff notes.

## Admin-side behavior

Staff work tickets from the shared Requests queue.

From there they can:

- read the conversation
- reply to the user
- leave internal notes
- update status
- move the thread into the right working state

Tickets are intentionally handled alongside Contact, Abuse, and DMCA so staff do not need four separate queue mental models.

## Status flow

The exact labels can evolve, but the main operating pattern is:

- new or open
- waiting on staff
- waiting on user
- closed

The important thing is to keep status meaningful instead of treating it like a cosmetic flag.

## Internal notes

Internal notes are for staff only.

Use them for:

- handoff context
- investigation notes
- moderation-sensitive details
- reminders for follow-up

They should never be used as a substitute for the actual user reply when the user needs an answer.

## Email behavior

Ticket notifications depend on the Email and Tickets settings areas.

That includes things like:

- staff-reply notifications
- close notifications
- reminder behavior
- ticket-related templates

If ticket email behavior feels wrong, check:

- [Email and SMTP](Email-and-SMTP)
- [Config Hub Reference](Config-Hub-Reference)

## Security and rate limits

Tickets now participate in the broader public request protection model.

That means support flows can depend on:

- email verification policy
- captcha placement
- support rate limits
- queue health

## Good operator flow

1. read the whole thread
2. add an internal note if the case needs handoff context
3. reply clearly to the user
4. update status last

If ticket volume starts to feel like a system symptom instead of isolated user questions, cross-check:

- [Admin Dashboard Guide](Admin-Dashboard-Guide)
- [System Status and Diagnostics](System-Status-and-Diagnostics)

## Related pages

- [Requests and Compliance](Requests-and-Compliance)
- [Config Hub Reference](Config-Hub-Reference)
- [Email and SMTP](Email-and-SMTP)
