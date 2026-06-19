# Infrastructure as Code (IaC)

Describing your servers/services as a file in version control instead of clicking
through a dashboard — so the setup is reproducible, reviewable, and self-documenting.
Same idea behind a Dockerfile, Terraform, a GitHub Actions workflow, or a Render
`render.yaml`.

**Why it came up:** grocery-helper ships a `render.yaml` Blueprint that declares the
backend web service (Docker runtime, region, health check path, env vars). Render can
build the service straight from that file — vs. the alternative of creating the same
service by hand in the dashboard (config that then lives on *their* servers, not in
your repo).

**Takeaway:** Config-in-a-file beats config-in-a-dashboard — anyone can recreate the
environment from git, and changes show up as a reviewable diff.
