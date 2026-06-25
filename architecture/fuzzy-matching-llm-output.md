# Matching LLM output back to your records: containment vs Jaccard

When an LLM references your existing records it *paraphrases* ("Basket feature") instead of
echoing the stored title ("Build in-app basket optimizer (Basket feature)"), so exact /
normalized-string matching silently fails. Use token-set similarity — but pick the metric
to fit the question (drop generic stop-words first):

- **Reference → record** ("is this the task the model says is done?"): **containment** —
  the model's short phrase is a *subset* of your longer title (overlap ÷ smaller set), plus
  an ambiguity guard (clear margin over the runner-up).
- **Record ↔ record** (de-dup: "are these two the same thing reworded?"): **Jaccard**
  (|∩| ÷ |∪|) — requires the token *sets* to largely coincide, so a short item isn't
  swallowed by a longer superset.

**Why it came up:** completions weren't being detected (needed containment) *and* re-scans
recreated reworded duplicates of already-done items (needed Jaccard). Containment
over-merges when used for de-dup; Jaccard under-matches when used for reference resolution.

**Takeaway:** containment for ref→record, Jaccard for record↔record. For de-dup, also span
**every status** (done/dismissed too) and **every overlapping record type**, or the
duplicate sneaks back in through another bucket. Offer a "reprocess everything" path, since
incremental passes see each piece of content only once.
