# TIL — Today I Learned

Short notes on concepts I picked up while building real projects. Each entry is:
**what it is**, **why it came up** (the actual moment — that's what makes it stick),
and a one-line **takeaway**.

Captured as a byproduct of solving real problems, then promoted here once they're
general enough to reuse across projects.

## Git
- [What is a monorepo?](git/what-is-a-monorepo.md)

## Docker
- [Docker build context](docker/build-context.md)
- [Bind your server to the `$PORT` env var](docker/bind-to-the-port-env-var.md)

## Node.js
- [Curate the env you pass to a spawned subprocess](node/subprocess-env-hygiene.md)

## Deployment & infra
- [Infrastructure as Code (IaC)](deployment/infrastructure-as-code.md)
- [Choosing a host, and why HTTPS needs a domain](deployment/choosing-a-host-and-https.md)
- [Free-tier PaaS: cold starts + ephemeral disk](deployment/free-tier-paas-cold-starts-and-ephemeral-disk.md)

## CI/CD
- [Gate every production-publish on CI (`workflow_run`)](ci-cd/gate-publish-on-ci-with-workflow-run.md)
- [Branch protection as rulesets: hard rules + a soft gate with bypass](ci-cd/branch-protection-rulesets.md)

## Tools
*What it's for, when to reach for it (and when not), and the honest trade-offs.*
- [Lighthouse is a lab score, not a verdict](tools/lighthouse-ci.md)
- [End-to-end tests: few, critical, and pointed at a real build (Playwright)](tools/playwright-e2e.md)
- [Sentry: the DSN is write-only ingest, and error tracking ≠ uptime](tools/sentry-error-monitoring.md)

## Databases
- [Backing up a SQLite DB in WAL mode needs more than `cp`](databases/sqlite-wal-backups.md)

## Web
- [CORS is a browser rule](web/cors-is-a-browser-rule.md)
- [Additive API changes are forward-compatible](web/additive-api-changes-are-forward-compatible.md)
- [Client-side faceted filtering](web/client-side-faceted-filtering.md)
- [IP-based geolocation personalization (and how to pin it)](web/ip-geolocation-personalization.md)
- [Stream progress for long requests with NDJSON](web/stream-progress-with-ndjson.md)

## Debugging
- [Cross-environment data parity](debugging/cross-environment-parity.md)
- [Kill dev servers by port, not `pkill -f`](debugging/kill-servers-by-port.md)

## Architecture & patterns
- [Event-driven capture should be opt-in](architecture/opt-in-event-capture.md)
- [Matching LLM output to records: containment vs Jaccard](architecture/fuzzy-matching-llm-output.md)
- [Program to an interface, and new backends plug in for free](architecture/program-to-an-interface.md)

## iOS / mobile
- [Bundle ID vs app name](ios/bundle-id-vs-app-name.md)
- [EAS Build → TestFlight](ios/eas-build-to-testflight.md)

## Claude Code
- [Custom slash commands](claude-code/custom-slash-commands.md)
- [Hooks (and what PreCompact can/can't do)](claude-code/hooks.md)

---

**27 entries.** Seeded from [grocery-helper](https://github.com/Ali0600/grocery-helper)
(a Berlin grocery-deal app — FastAPI + Expo, deployed to Render + TestFlight),
[ai-project-dashboard](https://github.com/Ali0600/ai-project-dashboard) (a Next.js + SQLite
tool that turns Claude Code conversations into Kanban boards),
[nutridex](https://github.com/Ali0600/nutridex) (a science-backed nutrition database —
Next.js + content-in-git, deployed on Vercel), and
[waystone](https://github.com/Ali0600/waystone) (a Three.js browser exploration RPG,
deployed to GitHub Pages).
