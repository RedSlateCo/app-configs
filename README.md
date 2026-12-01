# RedSlateCo App Configs

Public remote configuration and app-update manifests for RedSlateCo applications.

## Structure

Each project has its own JSON manifest under `apps/<project_key>.json`, keeping every app independent and lightweight to fetch:

```text
apps/
├── _template.json
└── pine_vault.json
```

## Raw CDN URLs

- **PineVault**:
  `https://raw.githubusercontent.com/RedSlateCo/app-configs/main/apps/pine_vault.json`

## Schema

Each `<project_key>.json` file scopes configuration under its top-level `<project_key>` and uses an `updates` block with per-platform configs (`android`, `ios`, `macos`, `windows`):

| Field | Type | Description |
| :--- | :--- | :--- |
| `latestVersion` | `string` | Latest released semantic version (`X.Y.Z` or `X.Y.Z+build`) |
| `minSupportedVersion` | `string` | Minimum allowed version; older installed versions trigger a mandatory update |
| `forceUpdate` | `boolean` | Instant kill-switch forcing a mandatory update whenever an update is available |
| `storeUrl` | `string` | Target store or download page URL for the platform |
| `releaseNotes` | `string` | Release notes displayed inside the in-app update dialog |

## Adding a New Project

1. Copy `apps/_template.json` to `apps/<new_project_key>.json`.
2. Replace `<project_key>` and fill in the platform sections needed for your app.
3. Commit and push to `main` — the raw URL `https://raw.githubusercontent.com/RedSlateCo/app-configs/main/apps/<new_project_key>.json` updates automatically.
