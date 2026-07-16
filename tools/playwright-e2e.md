# End-to-end tests: few, critical, and pointed at a real build

**End-to-end (e2e)** tests drive a real browser through your running app the way a user does. They are
the only tests that exercise the real wiring — router, build output, data loading, hydration, env
config, third-party scripts — so they catch integration bugs that unit and component tests
structurally cannot: *a passing unit test proves a function works, not that it's reachable from a
page.* The price is wall-clock time and a suite that breaks whenever the UI legitimately changes,
which is why **the correct number of e2e tests is small and deliberate**.

**Playwright** (Microsoft) is the current default for new suites. Its two features that actually
matter: **auto-waiting** — before `click()` it checks the element is visible, stable across two
animation frames, hit-testable, and enabled, which deletes the entire `sleep(500)` genre of flake —
and the **trace viewer**, which hands you DOM snapshots + network + console for the exact failed CI
run. Parallelism, sharding, and real WebKit/Firefox are free and local, with no SaaS account: that's
the biggest structural cost difference vs Cypress.

**When to reach for it:** guarding a handful of critical journeys; verifying a **real production
build** (`next build && next start` via the `webServer` config), which catches SSG/hydration/route
bugs that a dev server papers over; any bug class that only exists in a browser (hydration mismatch,
overlay stacking, focus traps, hit-testing); smoke-testing a deployed URL post-deploy to prove the
feature actually shipped rather than that the deploy job went green.

**When not to:** pure functions (scorers, formatters) — unit tests enumerate 50 cases in a
millisecond; data validation — a schema script over the JSON is instant and exhaustive where an e2e
checks one page; exhaustive matrix coverage (an e2e per content entry is how a 40-second suite becomes
a 40-minute one); implementation details ("has class X" — test the rendered output or don't test it);
third-party surfaces you don't control — mock them at the network layer.

**Cons:** slow in absolute terms and always will be, and the gap compounds per spec. Flake never
reaches zero — it relocates from `sleep()` to app async state, storage pollution between tests, and
starved runners; Playwright makes flake *cheaper to diagnose*, not absent. **`retries: 1` in CI is a
flake anaesthetic**: it converts a failing test into a passing one and hides a real intermittent bug
unless someone actually reads the flaky count, which nobody does by default. Maintenance is real — a
DOM refactor breaks specs that were testing nothing wrong, and the fix is manual every time.

**Gotchas:**
- `expect(await locator.isVisible()).toBe(true)` silently discards all auto-retry — the `await` must be
  *outside*: `await expect(locator).toBeVisible()`. The #1 self-inflicted flake source.
- An element with `opacity: 0` counts as **visible** (it still has a bounding box) — a faded-out
  overlay can keep eating clicks while your test insists it's gone.
- `webServer.url` treats **4xx as ready** — it checks for a response, not a healthy one — so a server
  booting straight into a 404 wall looks "up" and every spec then fails confusingly.
- `reuseExistingServer: true` will happily run the whole suite against a stale dev server you forgot
  was running: green tests, zero relationship to your current code.
- Since **1.57**, `chromium` means Google's Chrome for Testing, not Chromium — *except* on Arm64 Linux
  — so an Apple-Silicon local run and an x64 CI run aren't testing the identical binary.
- Playwright's own CI doc **recommends `workers: 1`** in CI (stability over speed) and **advises
  against caching browser binaries** — restore time is comparable to download time, and the
  apt-installed OS deps aren't cacheable regardless. Both are current, deliberate guidance, not stale
  advice. The official **Docker image** (`mcr.microsoft.com/playwright:v<ver>-noble`) is the real fix:
  browser + deps + version-lock, and it deletes the flaky network step entirely.

**Alternatives:** **Cypress** — nicer time-travel DX and a big ecosystem, but no WebKit, in-browser
execution imposes real multi-tab/multi-origin limits, and free Cloud caps at ~500 test results/month,
so at scale you pay for orchestration Playwright gives away. **Selenium/WebDriver** — unmatched
language breadth and the only answer for legacy-browser or enterprise-grid mandates; no auto-waiting,
and you assemble runner/reporter/parallelism yourself. **Puppeteer** — Chrome-only *library*, not a
framework (no runner, no assertions); fine for scripting/scraping, never for a new suite.
**Testing Library + Vitest** — *not* e2e: jsdom, no real browser, ~100x faster, and where most
behaviour tests should actually live.

**Why it came up:** adding e2e to NutriDex — four specs (search→item, quiz→results, compare, browse)
against a real production build via `webServer`, chromium only, `retries: 1` in CI. Two lessons the
hard way: `npx playwright install --with-deps` runs `apt-get update` and therefore inherits the
runner's third-party apt repos' uptime, which turned an unrelated docs PR red; and we cache the browser
binaries, which Playwright's own docs say usually isn't worth it — the Docker image would have fixed
both the cache question and the apt flake in one move.

**Takeaway:** Write few e2e tests, point them at a production build, assert rendered outcomes rather
than proxy properties — and remember `retries` hides flake rather than fixing it.
