# Free-tier PaaS: cold starts + ephemeral disk

Free hosting tiers (Render, Fly, Railway, …) typically **sleep your service after
~15 min idle** — the next request cold-starts the container, so the first call is
slow — and give you an **ephemeral filesystem** that's wiped on every deploy and
restart.

**Why it came up:** The grocery-helper backend on Render's free tier — the first
`/health` after a sleep took ~22 s (cold start + a boot scrape), and because its
SQLite file lives on the ephemeral disk, every deploy recreates the schema from
scratch (`create_all`). So a new DB column auto-applied on Render with no migration,
while local dev still needed a manual recreate.

**Takeaway:** on a free PaaS, never rely on local disk for persistence (use a managed
DB or a persistent disk), and design for a slow first request after idle (or ping
`/health` to pre-warm).
