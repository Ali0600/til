# Cross-environment data parity

When the same logic runs in two places (dev vs prod, two regions, two hosts), verify they
produce the **same output for the same input** before trusting either. Bugs hide in the seam
between environments that are never compared head-to-head.

**Why it came up:** grocery-helper's scraper returned a different number of deals on Render
(Frankfurt) than on the local Mac (Berlin) for the same postal code. Each looked plausible
*alone*; the gap — wrong-region data in production — only surfaced when the iOS app (hitting
Render) and the web app (hitting localhost) were put side by side. Hermetic fixture tests
couldn't catch it (no live host), and a downstream dedup made the app *look* consistent. I'd
also first hand-waved the gap as "throttling" before measuring.

**Takeaway:** for anything host/IP/locale/tenant/clock-dependent, make parity an explicit
check — diff the two environments' output for the same input. A count that varies by host or
run is a bug signal, not noise; "more data" isn't "better data"; and measure the real values
before explaining an anomaly.
