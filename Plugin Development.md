# plugin development

This guide covers the plugin structure Fyuhls expects and the safest way to extend the product without patching core files.

## plugin location

Plugins live under the project plugin area and are loaded by the application at runtime.

Use plugins for:

- new admin tools
- new routes
- new cron tasks
- new database tables or columns tied to the plugin

## minimum plugin shape

A plugin should:

- implement the expected Fyuhls plugin interface
- register its own routes explicitly
- clean up after itself on deactivate or uninstall when that is safe

## database schema support

Fyuhls supports plugin-provided schema definitions so plugins can declare:

- new tables
- new columns on existing tables
- indexes required for the plugin feature

That makes plugin installs and schema checks much easier to manage than hand-editing SQL after deployment.

## good plugin habits

1. keep plugin code self-contained
2. namespace everything clearly
3. log operational failures without leaking secrets
4. avoid editing core files when a route, view override, or plugin setting will do
5. test install, activate, deactivate, and uninstall on a disposable environment first

## what not to do

- do not assume your plugin owns core tables that other features also use
- do not store secrets in plain view if the plugin can use encrypted settings
- do not rely on admin-only UI checks without backend permission checks too

## deployment advice

- ship plugins as deliberate, versioned units
- document any cron tasks or external services the plugin needs
- test plugin upgrades against a copy of production data before using them on a live site
