# Stream progress for long requests with NDJSON over fetch

A request that does many seconds of server work looks frozen — the user can't tell
"working" from "stuck." Instead of one opaque response, return a `ReadableStream` of
newline-delimited JSON: the handler emits `{phase, index, total}` events as it goes, then a
terminal `{result}` / `{error}`. The client reads `res.body.getReader()`, splits on `\n`,
and updates the UI live. No SSE or WebSocket needed — it works over a normal `fetch` POST.

**Why it came up:** a "Scan" button ran several slow LLM calls server-side with zero
feedback, so it looked hung. Streaming per-step events + a per-step elapsed timer made it
obviously alive.

**Takeaway:** for any operation over ~1–2s, stream coarse progress; a per-step timer (reset
on each step) is the cheapest "is it stuck?" signal — a frozen number means trouble. Set
`Cache-Control: no-transform` so proxies don't buffer the stream (verify with `curl -N`).
