# CORS is a browser rule (only)

CORS (Cross-Origin Resource Sharing) is a security mechanism enforced by **web
browsers**. When a page on origin A calls an API on a different origin B, the browser
blocks the response unless the API sends a header allowing origin A. Servers, native
mobile apps, and `curl` don't enforce CORS at all.

**Why it came up:** Setting `CORS_ORIGINS=*` on the grocery-helper backend. It only
matters for the Expo *web* build and the `/stats` dashboard (browser contexts) — the
native TestFlight app ignores CORS entirely.

**Takeaway:** A CORS error is always browser ↔ server. `*` is fine for a public,
read-only API; restrict it to specific origins once there's auth or private data.
