# Kill dev servers by port, not `pkill -f` on the command

`pkill -f "next start"` / `pkill -f "PORT=3100"` can miss the real listener: the process
holding the socket is often a *child worker* with a different argv, and env vars like
`PORT=3100` aren't part of the command line at all, so `-f` never matches them. Starting a
second server on the same port also silently no-ops (the first keeps the socket), so you
keep hitting the old one.

**Why it came up:** a code change "wasn't working" — but a stale server was still bound to
the port serving the *old* build, and my name-based kills never touched it. Wasted time
suspecting the code.

**Takeaway:** target whatever holds the socket — `lsof -ti tcp:<port> | xargs kill -9` —
then confirm the port is free before restarting. When a fix "isn't showing," suspect a
stale process before you suspect your code.
