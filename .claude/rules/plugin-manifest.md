---
paths:
  - "**/.claude-plugin/**"
---

# Plugin manifest and marketplace

- `.claude-plugin/plugin.json`: the plugin id is `effort-router`, not `claude-effort-router`: ids that start with `claude-` are reserved for Anthropic.
- `.claude-plugin/marketplace.json`: the repo is its own marketplace (`source: "./"`).
- After a manifest change run `claude plugin validate .` (skill `check-change`).
