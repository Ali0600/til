# Event-driven capture should be opt-in, not capture-everything

An automation that fires on a generic lifecycle event will capture *all* of a user's
activity, not just the parts they care about — flooding the system with noise the user then
has to prune.

**Why it came up:** a global `SessionEnd` hook turned **every** folder I'd ever run the
tool in (including `/tmp`) into a tracked "project." The fix: only act on entities the user
has explicitly enrolled — flag a session only if its directory is *already* a known
project (added via an explicit command/backfill) — and filter transient/system paths.

**Takeaway:** scope broad event hooks to an allowlist / already-known entities and filter
junk sources, rather than capturing everything and making the user clean up afterwards.
(Complement of the related rule: also ignore the events your own tool generates.)
