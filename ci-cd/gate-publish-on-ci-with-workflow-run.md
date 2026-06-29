# Gate every production-publish on CI (`workflow_run`)

A deploy or release job that ships to users should *depend on* the same checks
(tests, lint, build) that gate the rest of your CI — otherwise it can publish even
when the build is red. The trap: a workflow triggered directly on `push` runs **in
parallel** with CI, not after it. GitHub's cross-workflow gate is the `workflow_run`
event — trigger the publish *after* the CI workflow completes, then check its
conclusion before doing anything.

**Why it came up:** grocery-helper's Render *deploy* job was gated (`needs: [backend,
docker-build]`), but the Expo **OTA publish** triggered on raw `push` to `main`
(`paths: ['mobile/**']`) — so a failing build could still ship a JS bundle straight to
phones. Re-triggered it via `workflow_run` after the `CI` workflow concluded, gated on
`if: github.event.workflow_run.conclusion == 'success'`. Two gotchas worth knowing:
`workflow_run` has **no `paths:` filter** (re-apply it with a `git diff HEAD~1 HEAD`
inside the job), and it checks out the default-branch HEAD by default — so pin `ref:
github.event.workflow_run.head_sha` to publish the *exact* commit that passed.

**Takeaway:** Enumerate every trigger that reaches production (push, schedule, manual,
another workflow) and confirm each one *waits for* CI — a push-triggered deploy racing
CI is a latent ship-broken-to-prod bug. CI passing ≠ the thing that shipped waited for it.
