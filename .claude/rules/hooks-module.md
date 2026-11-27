---
paths:
  - "**/hooks/**"
---

# Hooks module (`hooks/register.ts`)

`hooks/hooks.json` loads `register.ts`, the mod that sets the effort of every Opus step.

Hooks and their jobs:
- `turn.step`: runs before each model request and sets `effort` on Opus steps. First step: `$.store` key `firstStep`, else `DEFAULT_FIRST_STEP`. Later steps: the classifier.
- `tool.call`: keeps the last tool results per agent, as classifier input.
- `prompt.submit`, `turn.complete`: record the task text and the `ultrathink` turn.
- `command.run` on `effort`: a manual `/effort` pauses routing for the session; `/effort auto` resumes it.
- Apps (Zeron) change effort without `/effort`. So `turn.step` stores the first effort of each agent's session as `baseline:<session>` in `$.store`; a later different value pauses the session like `/effort`. `unpause` (or `/effort auto`) clears `manual:<session>` and `baseline:<session>`.
- `command.run` on `effort-router`: the `/effort-router` command (stats, start, unpause, disable, enable). Stats call `scripts/stats.py`; `start`, `disable` and `enable` write `$.store` keys that every session reads.

Constraints:
- No Node.js APIs in the module. All outside access goes through `$` (mods API): `$.model.complete`, `$.store`, `$.env`, `$.session`, `$.process`, `$.command`, `$.clock`, `$.plugin`.
- Never block a step: any classifier error runs the step at `FALLBACK`.
- Do not touch a step that is not on Opus, whose effort the user set by hand, or that is in an `ultrathink` turn.
- Logs go to `~/.claude/effort-router/logs`, outside the plugin folder, so updates keep them; never into the repo. Append with `$.process.run` (`cat >>`), never read-then-write: `$.fs.read` stops at 4 MiB and would cut a long log.
