# Rules migration report

- `AGENTS.md` (imported by `CLAUDE.md` as `@AGENTS.md`):
  - Layout, hooks, module constraints, logs: `.claude/rules/hooks-module.md`
  - Manifest, plugin id, marketplace: `.claude/rules/plugin-manifest.md`
  - Stats script: `.claude/rules/stats-script.md`
  - README "Measured" rule: `.claude/rules/readme-measured.md`
  - "Check a change" procedure: `.claude/skills/check-change/SKILL.md`
  - Left out: "Read README.md first" (README is product docs, read on demand). `AGENTS.md` stays in place for non-Claude agents as a pointer to these rules and the skill (its copy drifted and was removed); the `@AGENTS.md` import was removed from `CLAUDE.md` so the knowledge does not load twice.
