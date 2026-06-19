# Bind your server to the `$PORT` env var

Most hosting platforms (Render, Heroku, Fly) choose the port your app must listen on
and pass it in via a `PORT` environment variable. Your server has to read it, not
hardcode a port.

**Why it came up:** grocery-helper's Dockerfile ran `uvicorn ... --port 8000`, but
Render expects the app on its `$PORT` (default 10000). Changed the command to
`--port ${PORT:-8000}` (shell form, so the var expands) → uses Render's port in prod
and 8000 locally / in docker-compose.

**Takeaway:** Listen on `0.0.0.0:$PORT` with a local fallback. Hardcoding a port is
the classic "works on my machine, fails on deploy" bug.
