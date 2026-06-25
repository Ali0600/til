# Backing up a SQLite DB in WAL mode needs more than `cp`

In WAL (write-ahead logging) mode, recent *committed* writes live in a side-car `-wal`
file and aren't folded into the main `.db` until a checkpoint. So `cp app.db backup.db`
can capture a **stale** snapshot that's missing the newest rows.

**Why it came up:** before a data migration I `cp`'d the DB and the "backup" had only a
fraction of the rows — the rest were sitting in the `-wal` file. Switching to the engine's
online backup API captured the full, consistent set.

**Takeaway:** never back up a live WAL database with a plain file copy. Either copy
`*.db` + `*.db-wal` + `*.db-shm` together, run `PRAGMA wal_checkpoint(TRUNCATE)` first, or
use the online backup API (e.g. better-sqlite3's `db.backup(path)`) — otherwise a restore
silently loses recent data.
