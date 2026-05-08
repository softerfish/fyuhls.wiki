# Theme Overrides and Branding

Use theme overrides when you want to change appearance without rewriting core behavior.

## Safe goals

- branding
- footer and header changes
- marketing page copy
- layout-level visual tweaks

## Avoid

- mixing visual edits with security-sensitive core logic
- patching around installer or auth behavior in theme-level files

## Current operating note

Base URL and canonical handling should be aligned with the real production URL, not accidental request-host fallbacks.
