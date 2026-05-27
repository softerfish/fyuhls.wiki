# Theme Overrides and Branding

Use theme overrides when you want to change appearance without rewriting core behavior.

Use **Site Content** instead when the goal is just to edit public copy.

## Best use cases

Theme overrides are a good fit for:

- branding
- footer and header presentation
- homepage layout changes
- account-area visual polish
- marketing page structure
- style-level component changes

Site Content is a better fit for:

- homepage copy
- FAQ copy
- contact-page wording
- DMCA-page wording
- footer text and custom footer links
- API or creator-rewards marketing copy

## Current override order

Fyuhls checks views in this order:

1. `themes/custom/`
2. the active theme view path
3. core views under `src/View/`

That means a copied template in `themes/custom/` wins over the theme and the core app.

## Safe override workflow

Recommended workflow:

1. find the core view you want under `src/View/`
2. copy it into `themes/custom/` using the same relative path
3. edit the copied file there instead of editing core files

Example:

- copy `src/View/home/index.php`
- to `themes/custom/home/index.php`

## Site Content compatibility

This matters more now that fyuhls has a real Site Content editor.

If a custom override replaces a page that normally uses Site Content helpers, the override can bypass the admin-managed content flow unless it still calls the same helper layer.

Current implementation note:

- custom themes should call `\App\Service\SiteContentService::page(...)` with the matching page key and locale when they are overriding a Site Content-driven public page

The Site Content editor now warns admins when custom overrides may be bypassing those helpers.

## Good branding boundaries

- visual identity
- layout adjustments
- CSS and presentation tweaks
- safe view-level markup changes

## Avoid

- mixing visual edits with security-sensitive core logic
- patching around installer or auth behavior in theme-level files
- overriding payment, upload, or moderation logic just to force a visual outcome
- editing core files directly when a custom override would do

## Update safety

Custom overrides are safer during updates than editing core views directly.

Important paths to protect during manual updates:

- `themes/custom/`

If you edited core files instead of using a custom override path, those changes are much easier to lose during updates.

## Current operating note

Base URL and canonical handling should be aligned with the real production URL, not accidental request-host fallbacks.

## Related pages

- [Site Content Editor](Site-Content-Editor)
- [Installation and Deployment](Installation-and-Deployment)
- [Config Hub Reference](Config-Hub-Reference)
