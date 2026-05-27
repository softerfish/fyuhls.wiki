# Plugins

Plugins are for optional operator extensions. Core fyuhls features like rewards, storage providers, and two-factor auth are built into the script already and do not belong in the plugin manager.

This page is the operator guide. If you are building plugins, use [Plugin Development](Plugin-Development).

## Supported workflow

1. Upload a plugin ZIP in admin or place a plugin folder under `src/Plugin/`.
2. Install it so fyuhls can register it and run its install logic.
3. Review what it changes before activation.
4. Activate only after that review.
5. Deactivate before uninstalling.

## Good use cases

Plugins make the most sense for:

- custom monetization integrations
- site-specific workflow tools
- partner integrations
- experimental features you do not want merged into core

## Operational rules

### Treat plugins as trusted code

A plugin runs inside the same app context as the main script. That means it can potentially access:

- the database
- configuration
- storage
- user data
- background workflows

Only install plugins you trust.

### Preserve plugin files during manual upgrades

If you do manual code upgrades, make sure `src/Plugin/` is preserved or your installed plugin files can disappear even if the database still remembers the plugin.

### Review before activation

Before turning on a plugin, confirm:

- what problem it solves
- whether it overlaps built-in behavior
- whether it changes checkout, uploads, storage, rewards, or admin permissions
- whether rollback is clear if the plugin causes trouble

## When not to use plugins

Do not reach for a plugin when the feature already exists in core admin. Check built-in areas first:

- [Config Hub Guide](Config-Hub-Guide)
- [Storage Nodes](Storage-Nodes)
- [Creator Rewards](Creator-Rewards)
- [Two-Factor Auth](Two-Factor-Auth)

## Related pages

- [Plugin Development](Plugin-Development)
- [Config Hub Guide](Config-Hub-Guide)
- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
