---
name: check-change
description: Use after any change to the effort router (hooks module, manifest, stats script) to validate, test and run it in one session.
---

# Check a change

1. Validate the plugin: `claude plugin validate .`
2. Test the stats: `python3 scripts/stats_test.py`
3. When Claude Code is active (skip while paused per global `models`), run it in one session without installing (`--setting-sources ""` keeps an installed copy out):
   `claude --plugin-dir . --setting-sources "" --model claude-opus-5-5`
4. Read the newest file in `~/.claude/effort-router/logs`: one line per step, with `effort` and `reason`.

Type-checking requires adding `tsconfig.json` and installing `tsc` (step 3 writes mods API types to `.claude-plugin/types/claude-code/index.d.ts`).
