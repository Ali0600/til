# Claude Code: hooks (and what PreCompact can/can't do)

Hooks are shell commands the harness runs on lifecycle events, configured in
`~/.claude/settings.json` under `"hooks"` (event → matcher groups →
`{type: command, command}`). They run deterministically — but a shell command can
only do side effects or inject text; it can't *generate* a thoughtful response.

**Key gotcha — not every event can talk back to the model:**
- **`PreCompact`** runs *before* compaction but **cannot inject context** the model
  acts on (it's backup/logging only; it can block compaction with exit 2). There's
  no model turn between the hook and the summarisation, so "remind me to do X before
  compacting" does **not** work there.
- **`SessionStart`** (matchers `startup` / `resume` / `clear` / `compact`) **can**
  add context — anything it prints to stdout (or `hookSpecificOutput.additionalContext`)
  is handed to the model. `source: compact` fires right *after* a compaction.

**Why it came up:** Wanted a hook to make sure learnings get saved when a long chat
compacts. PreCompact looked right but can't nudge the model, so the working version
is a `SessionStart` hook with matcher `compact` that injects a reminder to flush
learnings to `docs/learnings.md`.

**Takeaway:** use a hook for deterministic side effects or to *inject context*
(SessionStart / UserPromptSubmit) — not to make the model act mid-flow; PreCompact is
backup-only. For anything generative, a CLAUDE.md rule or a slash command is the right
tool.
