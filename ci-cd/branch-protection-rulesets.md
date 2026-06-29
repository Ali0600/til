# Branch protection as rulesets: hard rules + a soft gate with bypass

GitHub **rulesets** protect a branch — block force-push/deletion, require pull
requests, require status checks to pass before merge. The key subtlety: **bypass is
per-ruleset, not per-rule.** So "nobody — including admins — may force-push or delete
`main`" and "an admin may still push docs straight to `main`" *cannot* live in the same
ruleset. Split them into two: one *protect-history* ruleset with **no bypass**, and one
*require-green-PR* ruleset with an **admin bypass**.

**Why it came up:** a solo repo (grocery-helper) whose `main` triggers a Render deploy
and an OTA release — I wanted enforced safety on the paths that ship, without PR
ceremony for zero-risk docs. Setup: ruleset A = `deletion` + `non_fast_forward`, no
bypass (binds even me); ruleset B = `required_linear_history` + `pull_request` (0
approvals, squash-only) + `required_status_checks`, with the Admin role as an `always`
bypass. Things that bit: `required_status_checks` effectively *forces a PR* — you can't
push a not-yet-passing commit to the protected branch — which is exactly why the admin
bypass is what preserves direct-to-`main` for docs; a check `context` is the CI **job
name** (e.g. `Backend (ruff + pytest + alembic)`); a job that only runs *after* merge
(a deploy job) can't be a required *pre-merge* check; and via the REST API the bypass
actor for the Admin role is `{ "actor_id": 5, "actor_type": "RepositoryRole" }`.

**Takeaway:** Model branch protection by which rules must bind *everyone* vs which need
an escape hatch, and put them in separate rulesets — and remember required status checks
imply a PR flow.
