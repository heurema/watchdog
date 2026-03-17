---
name: watchdog-update
description: Rescan project manifests and regenerate herald feed sources
---

Run the watchdog CLI to regenerate herald-compatible YAML sources from project manifests.

Use the Bash tool:

```bash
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
