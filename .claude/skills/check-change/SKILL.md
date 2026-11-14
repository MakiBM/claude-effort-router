---
name: check-change
description: Use after any change to the effort router (hooks module, manifest, stats script) to validate, test, type-check and run it in one session.
---

# Check a change

1. Validate the plugin: `claude plugin validate .`
2. Test the stats: `python3 scripts/stats_test.py`
3. Type-check `hooks/register.ts`: after the plugin has loaded once, `.claude-plugin/types/` holds the mods API types; then `tsc -p .`.
4. Run it in one session without installing (`--setting-sources ""` keeps an installed copy out):
   `claude --plugin-dir . --setting-sources "" --model claude-opus-5-5`
5. Read the newest file in `~/.claude/effort-router/logs`: one line per step, with `effort` and `reason`.
