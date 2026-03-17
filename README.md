# watchdog

Claude Code plugin for [watchdog-cli](https://github.com/heurema/watchdog-cli) — manifest-to-feed generator for [herald](https://github.com/heurema/herald).

Scans project manifests (Cargo.toml, pyproject.toml, plugin.json) and generates herald-compatible YAML source files for dependency release monitoring.

## Architecture

```
watchdog-cli (Rust binary)     ← does the work
  └── watchdog (this plugin)   ← thin wrapper for Claude Code sessions
        └── herald             ← consumes the generated feeds
```

The plugin provides slash commands that invoke the CLI. The CLI must be installed separately.

## Install

### 1. Install the plugin

```
claude plugin install watchdog@emporium
```

### 2. Install the CLI

Run `/watchdog-setup` in a Claude Code session, or manually:

```
cargo install --git https://github.com/heurema/watchdog-cli.git --locked
```

### 3. Configure

Create `~/.config/watchdog/config.toml`:

```toml
[sources]
scan_roots = ["~/works", "~/personal"]
output_path = "~/.herald/watchdog-sources.yaml"
```

### 4. Connect to herald

Add to `~/.herald/config.yaml`:

```yaml
includes:
  - ~/.herald/watchdog-sources.yaml
```

## Commands

| Command | What it does |
|---------|-------------|
| `/watchdog-setup` | Check prerequisites, install CLI |
| `/watchdog-update` | Rescan manifests, regenerate feeds |
| `/watchdog-status` | Show health and last generation stats |

## Dependencies

- **watchdog-cli** — Rust binary ([heurema/watchdog-cli](https://github.com/heurema/watchdog-cli))
- **herald** — news digest plugin ([heurema/herald](https://github.com/heurema/herald))
- **cargo** — for building watchdog-cli from source
