---
name: check-change
description: Use after any change to the effort router (hooks module, manifest, stats script) to validate, test and run it in one session.
---

# Check a change

1. Validate the plugin: `claude plugin validate .`
2. Test the stats: `python3 scripts/stats_test.py`
3. Type-check: obsolete as written (2026-11-27). The repo has no `tsconfig.json` and the sandbox has no `tsc`. The engine writes the mods API types to `.claude-plugin/types/claude-code/index.d.ts` when step 4 loads the plugin with `--plugin-dir .`; a type-check needs a `tsconfig.json` first.
4. Run it in one session without installing (`--setting-sources ""` keeps an installed copy out):
   `claude --plugin-dir . --setting-sources "" --model claude-opus-5-5`
5. Read the newest file in `~/.claude/effort-router/logs`: one line per step, with `effort` and `reason`.
