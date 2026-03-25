```
                 __       __        __
 _      ______ _/ /______/ /_  ____/ /___  ____ _
| | /| / / __ `/ __/ ___/ __ \/ __  / __ \/ __ `/
| |/ |/ / /_/ / /_/ /__/ / / / /_/ / /_/ / /_/ /
|__/|__/\__,_/\__/\___/_/ /_/\__,_/\____/\__, /
                                        /____/
```

**Manifest-to-feed generator for dependency monitoring.**

[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-5b21b6?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Scans project manifests and generates [herald](https://github.com/heurema/herald)-compatible YAML source files for dependency release monitoring.

---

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
