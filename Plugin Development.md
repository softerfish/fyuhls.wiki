# Plugin Development

Plugins extend fyuhls, but they are trusted PHP code and need to stay inside the app's safety guardrails.

Use plugins when you need:

- optional operator-only extensions
- custom admin or frontend hooks
- local routes that are specific to your install
- plugin-owned tables or columns managed through the self-healing schema path

Do not use plugins for features the core app already owns, such as:

- storage providers
- creator rewards
- two-factor authentication
- the normal package or checkout flow

## Where plugins live

Fyuhls loads plugins from:

- `src/Plugin/`

Each plugin lives in its own directory and is expected to use a matching class name and metadata file.

Example structure:

```text
src/Plugin/MyPlugin/
  MyPluginPlugin.php
  plugin.json
```

## Required metadata and class shape

Current loader expectations:

- the directory name must stay inside the expected plugin base
- the main class must follow `\Plugin\DirectoryName\DirectoryNamePlugin`
- the plugin must implement `App\Core\PluginInterface`
- a `plugin.json` file must exist for admin discovery and install handling

The example plugin in the repo shows the current naming pattern:

- `src/Plugin/ExamplePlugin/ExamplePluginPlugin.php`
- `src/Plugin/ExamplePlugin/plugin.json`

## Current interface contract

The plugin interface currently expects:

- `registerRoutes(Router $router): void`
- `install(): bool`
- `activate(): bool`
- `deactivate(): bool`
- `uninstall(): bool`
- `getDatabaseSchema(): array`

## Routes and hooks

Plugins register themselves during boot and can:

- add routes through the shared router
- add actions through `PluginManager::addAction(...)`
- add filters through `PluginManager::addFilter(...)`

The example plugin uses a simple hook:

- it attaches output to `header_start`

That makes plugins a good fit for optional integration points without editing core files directly.

## Database schema support

Plugins can define their own schema through `getDatabaseSchema()`.

That schema can:

- create plugin-owned tables
- add indexes and foreign keys
- inject plugin-owned columns into existing core tables

This is part of the self-healing database model, so installed plugins can keep their required structure aligned without asking operators to hand-run SQL every time.

## Admin plugin manager behavior

Operators can manage plugins from:

- **Admin -> Plugins**

Current behavior includes:

- install
- activate
- deactivate
- uninstall
- settings entry for active plugins
- a plugin ZIP upload policy switch

## ZIP upload safety

Plugin ZIP uploads are intentionally defensive.

Current hardening includes:

- ZIP-only upload acceptance
- path validation to block Zip Slip and unsafe extraction targets
- plugin metadata checks
- extracted file-count and size controls
- plugin path confinement inside the plugin base

There is also an admin upload policy toggle so operators can disable ZIP uploads outside planned install or update windows.

## Good habits

- keep plugin directory names simple and alphanumeric
- treat plugin activation as a staging-tested deployment step
- validate any filesystem paths you accept
- keep plugin settings and routes narrowly scoped
- use plugin schema definitions instead of hidden manual table drift
- assume uninstall should be deliberate and clean

## Related pages

- [Public API](Public-API)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Installation and Deployment](Installation-and-Deployment)
