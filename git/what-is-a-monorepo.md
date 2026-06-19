# What is a monorepo?

One Git repository that holds multiple distinct projects/apps, instead of a separate
repo per project.

**Why it came up:** grocery-helper keeps the Python backend (`backend/`) and the
React Native app (`mobile/`) in the same repo, so they version and ship together.

**Takeaway:** Monorepo = many projects, one repo. Tools then need to be told *which
subfolder* to act on — see [Docker build context](../docker/build-context.md) and
"Root Directory" settings on hosts like Render.
