# Docker build context

The folder Docker uses as the root when building an image. Every `COPY`/`ADD` path in
a Dockerfile is relative to the **context**, not to where the Dockerfile lives.

**Why it came up:** Deploying grocery-helper (a [monorepo](../git/what-is-a-monorepo.md))
to Render. The Dockerfile sits in `backend/`, and `COPY requirements.txt .` only
resolves if the context is `backend/`. Setting Render's **Root Directory = backend**
makes that the context (the `render.yaml` does it with `dockerContext: ./backend`).

**Takeaway:** In a monorepo, point the build context at the sub-app, not the repo
root — otherwise `COPY` can't find your files and the build fails.
