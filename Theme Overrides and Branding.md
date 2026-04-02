# theme overrides and branding

This guide explains how to change the Fyuhls frontend safely without patching core view files directly.

## override order

Fyuhls resolves frontend views in priority order:

1. your custom override location
2. the active named theme
3. the core fallback views in `src/View/`

That means the safest customization pattern is to copy the specific view you want to change into your custom theme area and edit the copy there.

## recommended workflow

1. identify the core view you want to change
2. mirror that path in your custom theme area
3. copy the file
4. edit only the copied file
5. test the page while logged out and logged in if the page changes by user state

## best files to override first

- public landing page
- public header
- public footer
- package or pricing sections
- rewards and affiliate marketing pages

## branding controls

You can handle branding at two levels:

- admin-level settings for site name, logos, and other content-driven branding
- theme-level overrides for structure, layout, navigation, and custom CSS

Use admin settings first for simple brand updates. Use theme overrides when the actual layout or markup needs to change.

## custom css

Small design changes can often live in custom CSS. Larger changes should use view overrides instead of giant CSS patches.

## troubleshooting

### changes do not appear

- confirm the override path matches the core view path exactly
- clear browser cache
- make sure you changed the active theme or custom override in the right location

### page breaks after an override

- compare your custom file against the current core file
- check for missing includes such as shared header or footer files
- remove the override temporarily to confirm the custom copy is the cause
