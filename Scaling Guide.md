# Scaling Guide

The Scaling Guide is the plain-language operator page behind `/admin/scaling`.

Use it when you need to answer:

- who is doing most of the work during downloads right now
- whether Fyuhls is staying involved longer than it needs to
- which settings help throughput
- which product choices add more live enforcement work

It is not a raw infrastructure dump. The page is intentionally high-level so operators can reason about scale without exposing internal endpoints, bucket names, or host details.

## What the page is for

The Scaling Guide translates the current install into a simple story:

- how downloads are probably being delivered
- what already helps throughput
- what conflicts may be pushing the app toward heavier work
- which admin areas are worth opening next

It is especially useful for teams that do not want to reverse-engineer storage, CDN, package, and rewards settings from half a dozen pages.

## What you will see

Common sections include:

- **Current Scaling Profile**
- **Current Behavior**
- **Install-Specific Recommendations**
- **Common Download Situations**
- **Throughput Helpers**
- **Verification-Heavy Features**
- **Scaling Conflicts**
- **Package Pressure**
- **Quick Actions**
- **Storage Delivery Snapshot**

Higher-permission viewers may also see broader policy guidance. Lower-permission viewers get a reduced, storage-focused version.

## How to read the page

### Current Scaling Profile

This is the quick verdict.

It answers:

- does the install look light, mixed, or heavy under load
- are you closer to storage-led delivery or app-led delivery
- are there obvious settings that deserve a second look

Do not treat it as a benchmark. Treat it as a triage summary.

### Current Behavior

This section explains, in plain language, who is likely doing the work in common requests:

- Fyuhls approves the request
- storage or the CDN serves the file
- or Fyuhls has to stay involved longer

This is the section most non-server admins should read first.

### Install-Specific Recommendations

These are not generic tips. They are built from the current install shape.

Common themes include:

- object storage and CDN redirects for busy public traffic
- Nginx handoff for local-storage installs
- reducing live tracking or verification work if the app is carrying too much delivery weight

### Verification-Heavy Features

These are not "bad" features. They are features that make Fyuhls watch the download more closely.

Examples include:

- verified completion for rewards
- active download tracking
- stricter package or bandwidth enforcement

These settings can be the right business choice. The page is simply showing the throughput tradeoff.

### Package Pressure

This section helps explain when package design adds more work during downloads.

Examples:

- daily bandwidth tracking
- concurrent-download controls
- stricter public/private or guest/member differences

Again, these are valid product choices. The guide is just showing how they affect scale behavior.

## Reduced view and permissions

The page is intentionally permission-aware.

Storage-focused viewers can still understand:

- delivery shape
- throughput helpers
- storage delivery snapshot

But they do not get the full monetization or package-policy view.

That makes the page safer to share with narrower staff roles while still keeping it useful.

## Security posture

The page is designed to stay safe from a disclosure standpoint:

- no raw bucket names
- no raw internal paths
- no private endpoints
- no direct host inventories beyond high-level delivery class and provider class

It is meant to help operators reason about scale, not leak infrastructure.

## Best way to use it

1. Read the verdict first.
2. Check Current Behavior to understand who is doing the work.
3. Review Install-Specific Recommendations and Scaling Conflicts.
4. Use Quick Actions to jump into the real admin page that can change the tradeoff.
5. Cross-check with [System Status and Diagnostics](System-Status-and-Diagnostics) if the issue is already affecting users.

## Related pages

- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Storage Nodes](Storage-Nodes)
- [Config Hub Reference](Config-Hub-Reference)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
