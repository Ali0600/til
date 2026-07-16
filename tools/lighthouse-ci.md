# Lighthouse is a lab score, not a verdict — gate a11y/SEO, warn on performance

**Lighthouse** is Google's open-source page auditor: it loads one URL in headless Chrome with
emulated mobile hardware and simulated throttling, and scores it 0–100 across **Performance,
Accessibility, Best Practices, SEO** (PWA was removed in v12). **Lighthouse CI** (`lhci`, usually via
`treosh/lighthouse-ci-action`) runs the same engine per-PR and fails the job on `assert` thresholds.
The structural fact that should drive every decision with it: **Performance is lab-*inferred* and
drifts run to run, while a11y/SEO/best-practices are deterministic binary audits.** That asymmetry is
why one can be gated and the other can only advise.

**Lab vs field.** Lighthouse is a *lab* test in a synthetic environment; Google ranks on **CrUX field
data** from real users. A lab 100 is not evidence your Core Web Vitals pass. **INP is structurally
unmeasurable in a lab** (it needs real interactions), so Lighthouse substitutes TBT. If you already
have RUM (Vercel Speed Insights, say), that field data strictly dominates the lab number for the
question "is it fast for actual users?"

**When to reach for it:** a cheap regression net on a11y/SEO basics — deterministic, so they gate
cleanly at `['error', {minScore: 0.9}]` and effectively never flake; a pre-launch punch list (missing
alt text, unlabelled controls, no meta description); resource **budgets** (`budgetPath`), since a byte
count is deterministic where a timing isn't; a brand-new site with no CrUX entry yet.

**When not to:** as your accessibility compliance story; as the source of truth for CWV or ranking; as
a hard merge gate on the Performance score on shared runners (you'll revert good PRs over runner
noise and train everyone to click "re-run"); multi-page or authenticated crawls — it's single-page, so
reach for Unlighthouse or pa11y-ci.

**The a11y-score trap.** A 100 does not mean accessible. Automated tooling catches a minority of
issues, and the measured figures use *different denominators*: a 2018 UK GDS audit seeded 142 barriers
on a page and the best tool found 40%; Deque's 2021 report claims 57% of issue *instances* by volume.
Both are dated — and **Lighthouse runs only a subset of axe's rules** (~50 audits vs ~96 in full axe
DevTools), so its coverage is lower than either number. It cannot judge alt-text quality, reading
order, or keyboard traps.

**Cons worth knowing.** lhci is close to abandonware: as of 2026-07, `@lhci/cli` is still 0.x (0.15.1,
Jun 2025) and pins **lighthouse 12.6.1 while core shipped 13.4.0**, and the action has no v13 tag — so
lhci users sit a full major behind. The composite 0–100 score invites goodharting (defer everything,
lazy-load the LCP image, make the real experience worse). Simulated throttling extrapolates from one
unthrottled load rather than measuring, so it won't match DevTools or a real device. Google's own
variability guidance says not to run on burstable instances — which is exactly what GitHub-hosted
runners are.

**Alternatives:** **PageSpeed Insights** — same engine plus real CrUX data, free, but can't reach an
auth-gated preview or cleanly gate a build. **WebPageTest** — real devices and packet-level throttling,
best for deep one-off investigation, too slow per-PR. **axe-core via `@axe-core/playwright`** — the same
engine with the *full* rule set, asserted inside the e2e run you already have. **pa11y-ci** — crawls a
sitemap, which Lighthouse won't. **DebugBear / Calibre** — hosted trends on consistent hardware (they
solve runner noise by not using your runner); paid, no free tier.

**Why it came up:** wiring Lighthouse CI into NutriDex — a11y + SEO as hard gates (`error`, minScore
0.9), performance + best-practices advisory (`warn`), because CI runners are noisy and the Vercel
analytics scripts no-op off-platform, so CI audits a materially different page than users get. Traps
found on the way: the action's `runs` input defaults to **1**, not lhci's `numberOfRuns: 3` — the
noisiest possible sample; `lighthouse:recommended` demands a perfect score on every non-perf audit and
fails on day one; `temporaryPublicStorage: true` uploads the report to a **public** Google bucket; and
an `error` assertion only fails the *job* — if that workflow isn't a required status check it blocks
nothing, which is a gate that looks protective while merges sail past it.

**Takeaway:** Gate on Lighthouse's deterministic half (a11y, SEO, byte budgets), let the performance
score advise only — and never mistake a lab 100 for a real user's experience, or an automated a11y
pass for an accessible site.
