# Claude Code: custom slash commands

A custom `/command` is just a Markdown file: `~/.claude/commands/<name>.md` (global,
all projects) or `.claude/commands/<name>.md` (per project). The file's body is the
prompt injected when you run `/name`; optional YAML frontmatter sets `description`,
`argument-hint`, etc., and `$ARGUMENTS` interpolates whatever you type after the
command.

**Why it came up:** Built a `/learn` command (`~/.claude/commands/learn.md`) that
captures a session's teachable concepts into `docs/learnings.md` on demand.

**Takeaway:** to turn a reusable prompt into a one-word command, drop a Markdown file
in `~/.claude/commands/` — no plugin or config needed.
