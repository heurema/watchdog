---
name: watchdog-setup
description: Check prerequisites and install watchdog CLI binary
---

Check if `watchdog` CLI is installed and install it if missing.

Use the Bash tool to run each step sequentially:

**Step 1 — Check if already installed:**

```bash
if command -v watchdog &>/dev/null; then
  echo "watchdog CLI found: $(watchdog --version 2>/dev/null || echo 'unknown version')"
  echo "Location: $(which watchdog)"
  echo "Status: OK"
else
  echo "watchdog CLI: NOT FOUND"
  echo "Status: NEEDS INSTALL"
fi
```

If Status is OK, tell the user watchdog is already installed and stop.

**Step 2 — Check prerequisites:**

```bash
echo "=== Prerequisites ==="
command -v cargo &>/dev/null && echo "cargo: $(cargo --version)" || echo "cargo: NOT FOUND (install Rust: https://rustup.rs)"
command -v git &>/dev/null && echo "git: $(git --version)" || echo "git: NOT FOUND"
```

If cargo is not found, tell the user to install Rust first and stop.

**Step 3 — Install from source:**

```bash
cargo install --git https://github.com/heurema/watchdog-cli.git --locked 2>&1
```

**Step 4 — Verify:**

```bash
if command -v watchdog &>/dev/null; then
  echo "watchdog installed successfully: $(watchdog --version 2>/dev/null || echo 'ok')"
  echo "Location: $(which watchdog)"
else
  echo "ERROR: watchdog not found after install. Check that ~/.cargo/bin is in PATH."
fi
```

**Step 5 — Check config:**

```bash
if [ -f ~/.config/watchdog/config.toml ]; then
  echo "Config found: ~/.config/watchdog/config.toml"
else
  echo "No config found. Create one at ~/.config/watchdog/config.toml"
  echo "Minimal example:"
  echo ""
  echo '[sources]'
  echo 'scan_roots = ["~/works", "~/personal"]'
  echo 'output_path = "~/.herald/watchdog-sources.yaml"'
fi
```

Report the final status to the user.
