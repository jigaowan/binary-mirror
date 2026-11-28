# binary-mirror

Versioned binary archive mirror for upstream rolling releases (used by Nix/NUR packaging).

## Tag convention

Releases are namespaced by package name: `<pkg>/<version>`.

### DuckStation

- Workflow: `.github/workflows/mirror-duckstation.yml`
- Source: `stenzek/duckstation` (`latest` release `DuckStation-x64.AppImage`)
- Tag format: `duckstation/<YYYYMMDD.HHMM>-<sha256前7位>` (UTC asset `updated_at` + short sha256 digest)
