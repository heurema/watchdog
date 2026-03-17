---
name: watchdog
description: Use when the user wants to refresh dependency feeds, check what libraries/plugins their projects depend on, update herald sources from project manifests, or run watchdog CLI commands (generate, validate, import, doctor). Trigger phrases: "update feeds", "refresh sources", "what do my projects depend on", "scan dependencies", "watchdog".
---

# watchdog — Manifest-to-Feed Generator

watchdog is a Rust CLI that scans project manifests (Cargo.toml, pyproject.toml, plugin.json) and generates herald-compatible YAML source files for dependency release monitoring.

## Commands

| Command | What it does |
|---------|-------------|
| `watchdog generate` | Scan manifests → emit YAML to output_path |
| `watchdog generate --dry-run` | Print YAML to stdout, don't write file |
| `watchdog validate` | HTTP HEAD-check all generated feed URLs |
| `watchdog import --dry-run` | Show marketplaces from known_marketplaces.json |
| `watchdog doctor` | Check config, scan_roots, registries |

## Config

Located at `~/.config/watchdog/config.toml` (user-local, never committed).

## Integration with Herald

watchdog output is consumed by herald via the `includes:` directive in `~/.herald/config.yaml`:

```yaml
includes:
  - ~/.herald/watchdog-sources.yaml
```

## Typical Workflow

1. User adds a new dependency to a project
2. Run `/watchdog-update` to regenerate sources
3. Herald automatically picks up new feeds on next `/news-run`
