# Sentry: the DSN is write-only ingest, and error tracking ≠ uptime

**Sentry** catches unhandled exceptions in your app, dedupes them into **issues** with stack traces and
context, and alerts you. It answers a question logs, uptime checks, and analytics structurally cannot:
*which user just hit a bug, in what code, with what state?* An uptime ping proves the server answers
`/api/v1/health`; it says nothing about a client-side TypeError blanking the quiz for every Safari user
while that health check stays cheerfully green. **Grouping is the actual product** — 10,000 occurrences
of one bug become one issue with a counter, a first-seen release, and an assignee, which is what makes
it triageable where a log firehose isn't.

**A DSN (Data Source Name)** is literally a URL — `{protocol}://{public_key}@{host}/{project_id}` —
naming an ingest endpoint and the project to file events under, and nothing more. It is **write-only**:
shipping it in a client bundle is a design assumption, not a leak, and it grants no read access to your
issues. But it isn't nothing — anyone who scrapes it from your bundle can spray junk events and **burn
your quota**, so keep it in env config (rotatable under Project Settings → Client Keys) and set a
per-key rate limit. Do not confuse it with **`SENTRY_AUTH_TOKEN`** (for source-map upload), which *is* a
real secret and belongs only in CI/host env vars. The DSN's optional legacy `:secret` half is
deprecated — never treat it as a credential.

**Source maps** are what turn `chunk-4f2a.js:1:88231` back into your own code. Upload happens at
**build time** — and a build missing the auth token still succeeds, silently shipping an
un-symbolicated release.

**When to reach for it:** you ship any client-side JS to real users — a browser exception is invisible
to server logs, uptime pings, and analytics alike, so without it your only bug channel is a user who
bothers to email you; you have server routes where a throw becomes a 500 that gets logged but never
alerts; you want to know a deploy broke something within minutes (tag events with a release and get
"first seen in v1.4.2").

**When not to:** a truly static site with no client interactivity and no server routes; when you want
aggregate volume/trends — that's a logs/metrics job, and per-event billing makes Sentry a bad counter;
**as an uptime replacement** — Sentry only sees errors your app is alive enough to report, so a
hard-down host produces silence, not an alert; pre-launch with no users (you're the only one hitting
the bug and your console already shows it).

**Cons:** **noise** is the default failure mode — extensions, ad-blockers, and bots produce a steady
drip of unactionable issues, and you'll spend real time on `ignoreErrors` before the inbox is
trustworthy. **Quota burn** is trivially easy (a copy-pasted `tracesSampleRate: 1.0` eats the month in
an afternoon), and once exhausted **events are rejected outright — the tool goes blind precisely during
the incident that filled it**. PII/GDPR is genuinely on you: URLs and breadcrumbs happily carry query
params you never meant to export to a third party. The client bundle cost (~25–30 KB gzipped, depending
on tracing/replay — measure yours, don't trust the figure) loads on every page to catch errors on
approximately none of them. And pricing scales on *events*, so you pay for the 50,000th duplicate of a
bug you already know about — a perverse incentive to under-instrument.

**Gotchas:** **ad-blockers block sentry.io**, so a real slice of client errors never arrive unless you
proxy via `tunnelRoute` — at the cost of load on your own functions. Grouping is a heuristic: an
interpolated ID in an error message fragments one bug into thousands of issues, which is a triage
disaster *and* a quota event. The **EU data region is chosen at org creation and is irreversible** —
there is no US→EU migration for an existing SaaS org; the only path is a new org and losing history
(support can transfer an *annual* subscription's remaining credit, which is billing convenience, not
data migration). `sendDefaultPii` is deprecated in favour of `dataCollection` and slated for removal in
v11, so config copied from older blog posts will rot.

**Free tiers** (first-party pages, mid-2026 — these get re-cut often, so re-check rather than trust):
Sentry 5k errors + 5M spans + 50 replays, 30-day retention, 1 user · Rollbar 5k occurrences (down from
25k in Aug 2023) · Bugsnag 7.5k events · PostHog 100k exceptions.

**Alternatives:** **GlitchTip** — open-source and DSN-compatible, cheap to self-host, but the hosted
free tier is ~1k events/mo and it lags on tracing/replay. **Self-hosted Sentry** — a trap for a solo
dev: official minimums are 4 CPU / 16 GB RAM plus a large compose stack you now operate.
**Honeybadger** — indie-friendly, bundles errors + uptime + cron in one small bill, weaker APM.
**PostHog** — error tracking bolted onto product analytics with a large free allowance; sensible if you
want the analytics anyway, but the error tooling is younger. **Vercel logs + a drain** — no new vendor
and no bundle bytes, but no grouping, no client-side errors, no de-minification, and no alerting unless
you build it.

**Why it came up:** NutriDex already had a scheduled uptime job pinging `/api/v1/health` and Vercel
Analytics — and neither would ever tell me a client-side error had broken the quiz. That's the exact
gap error tracking fills, and it's why it's the one piece that can't be wired blind: the DSN is
account-specific, created when you make the project.

**Takeaway:** Error tracking, uptime, and analytics answer three different questions — don't let one
green check stand in for the others; and treat the DSN as public ingest but the auth token as a real
secret.
