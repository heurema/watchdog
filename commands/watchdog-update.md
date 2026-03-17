---
name: watchdog-update
description: Rescan project manifests and regenerate herald feed sources
---

Run the watchdog CLI to regenerate herald-compatible YAML sources from project manifests.

**Pre-check** — first verify the CLI is installed. Use the Bash tool:

```bash
if ! command -v watchdog &>/dev/null; then
  echo "ERROR: watchdog CLI not found. Run /watchdog-setup to install."
  exit 1
fi
watchdog generate 2>&1
EXIT=$?
if [ $EXIT -eq 0 ]; then
  echo "watchdog: all dependencies resolved, output written"
elif [ $EXIT -eq 2 ]; then
  echo "watchdog: partial output (some deps unresolvable)"
else
  echo "watchdog: error (exit $EXIT)"
fi
```

After running, report how many sources were generated (count from the YAML header comment).
