# Additive API changes are forward-compatible

Adding a new field to a JSON API response doesn't break existing clients — they
ignore keys they don't recognise. So you can deploy a backend change *before* the
client that consumes it ships.

**Why it came up:** Added `app_price_cents` to grocery-helper's `/api/offers` and
redeployed the backend while an older build was already on TestFlight. The old app
kept working (it just ignored the new field); the "App 2,99 €" badge only appears
once a new app build reads it.

**Takeaway:** *adding* fields is safe to deploy independently of clients; only
*removing* / *renaming* fields (or changing a type or meaning) breaks old clients —
that's when you version the API.
