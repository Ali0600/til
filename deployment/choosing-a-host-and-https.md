# Choosing a host, and why HTTPS needs a domain

Three broad ways to host a web app, by how much you manage:

- **Static hosting** (GitHub Pages, Netlify): serves prebuilt files over a CDN. Can't
  run a server or database. Great for frontends, useless for an API.
- **PaaS** (Render, Fly, Railway): you give it a Dockerfile/repo, it runs your server
  and hands you a free HTTPS URL (`yourapp.onrender.com`). Low ops.
- **IaaS / raw server** (AWS EC2): a bare Linux box — full control, but you manage the
  OS, process, reverse proxy, and TLS yourself.

**Why HTTPS needs a domain:** a trusted TLS cert (the padlock) is issued for a
*domain name*. Let's Encrypt will issue one for a domain you control, but **not** for
a cloud provider's shared hostname like `*.amazonaws.com`. PaaS hosts give you HTTPS
for free because *they* own the domain + wildcard cert.

**Why it came up:** Picking a host for the grocery-helper backend so the iOS/TestFlight
build could reach it (iOS requires HTTPS). GitHub Pages couldn't run it; EC2 would
have needed a domain + TLS setup; Render (PaaS) deployed the Dockerfile with HTTPS out
of the box.

**Takeaway:** Match the host to the workload — static for files, PaaS for "just run my
server," IaaS when you need control. No domain? Use a PaaS for instant HTTPS.
