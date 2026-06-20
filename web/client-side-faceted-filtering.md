# Client-side faceted filtering

For a bounded dataset, load it once and filter/sort it in the client across several
axes (facets), instead of a server round-trip per filter change. Snappy, and search
covers the whole set.

**Why it came up:** grocery-helper fetches all of a postal code's offers in one call
(capped at 2000) and does category, full-text search, store, and sort filtering
entirely in JS — instant chip switches, and search hits every offer. The plan is to
move search server-side only if a 4th chain pushes a PLZ past the cap.

**Takeaway:** client-side faceting is the simplest, snappiest option while the data
fits in one fetch; switch to server-side queries once it outgrows that.
