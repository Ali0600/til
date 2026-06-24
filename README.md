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

## Deployment & infra
- [Infrastructure as Code (IaC)](deployment/infrastructure-as-code.md)
- [Choosing a host, and why HTTPS needs a domain](deployment/choosing-a-host-and-https.md)
- [Free-tier PaaS: cold starts + ephemeral disk](deployment/free-tier-paas-cold-starts-and-ephemeral-disk.md)

## Web
- [CORS is a browser rule](web/cors-is-a-browser-rule.md)
- [Additive API changes are forward-compatible](web/additive-api-changes-are-forward-compatible.md)
- [Client-side faceted filtering](web/client-side-faceted-filtering.md)
- [IP-based geolocation personalization (and how to pin it)](web/ip-geolocation-personalization.md)

## Debugging
- [Cross-environment data parity](debugging/cross-environment-parity.md)

## iOS / mobile
- [Bundle ID vs app name](ios/bundle-id-vs-app-name.md)
- [EAS Build → TestFlight](ios/eas-build-to-testflight.md)

## Claude Code
- [Custom slash commands](claude-code/custom-slash-commands.md)
- [Hooks (and what PreCompact can/can't do)](claude-code/hooks.md)

---

**15 entries.** Seeded from [grocery-helper](https://github.com/Ali0600/grocery-helper)
— a Berlin grocery-deal app (FastAPI backend + Expo app, deployed to Render +
TestFlight).
