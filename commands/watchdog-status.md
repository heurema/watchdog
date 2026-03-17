---
name: watchdog-status
description: Show watchdog health and last generation stats
---

Run watchdog doctor and show the current output file stats.

**Pre-check** — first verify the CLI is installed. Use the Bash tool:

```bash
if ! command -v watchdog &>/dev/null; then
  echo "ERROR: watchdog CLI not found. Run /watchdog-setup to install."
  exit 1
fi
echo "=== Doctor ==="
watchdog doctor 2>&1

echo ""
echo "=== Output ==="
OUTPUT=$(grep '^output_path' ~/.config/watchdog/config.toml 2>/dev/null | cut -d'"' -f2)
OUTPUT="${OUTPUT/#\~/$HOME}"
if [ -f "$OUTPUT" ]; then
  SOURCES=$(grep "^# Sources generated:" "$OUTPUT" | cut -d: -f2 | tr -d ' ')
  GENERATED=$(grep "^# Source: watchdog generate @" "$OUTPUT" | sed 's/.*@ //')
  echo "Output: $OUTPUT"
  echo "Sources: $SOURCES"
  echo "Last generated: $GENERATED"
else
  echo "Output file not found. Run /watchdog-update first."
fi
```
