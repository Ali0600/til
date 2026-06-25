# Curate the env you pass to a spawned subprocess

A child process inherits whatever environment the parent has — including ambient
credentials and config (`ANTHROPIC_API_KEY`, a proxy `*_BASE_URL`, `NODE_OPTIONS`) that
can silently override how it behaves. Passing `{ ...process.env }` to `spawn()` makes the
child depend on *how the parent happened to be launched* — invisible and non-reproducible.

**Why it came up:** a dashboard that shells out to `claude -p` inherited an expired auth
token from the terminal that started the dev server, so every background call returned
`401` — even though the interactive CLI right next to it worked fine. The fix stripped
inherited `ANTHROPIC_*` from the child env (behind a flag) so the CLI fell back to its own
persistent login instead of the dead inherited token.

**Takeaway:** when you spawn a tool that has its *own* auth/config source, build the
child's env explicitly and drop the ambient vars that could poison it. Deterministic
behaviour beats "works depending on which shell launched it." Gate the stripping behind a
flag if some setups legitimately rely on those vars.
