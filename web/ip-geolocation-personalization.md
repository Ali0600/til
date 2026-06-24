# IP-based geolocation personalization (and how to pin it)

Many "local" web services pick what to show from the **requester's IP geolocation** on
first contact, then store that choice in a **cookie** the page reads thereafter. So the
*same URL returns different content from different hosts* — and once it's set, the cookie,
not the IP, actually drives the content.

**Why it came up:** grocery-helper's flyer scraper returned ~1500 offers from Render (a
Frankfurt datacenter) but ~1100 locally (Berlin) for the *same* postal code — meinprospekt
served *regional* brochures based on each host's IP. The fix was to send a `location`
cookie built from the target PLZ's coordinates; a Munich-coordinate cookie returned Munich
flyers even from a Berlin IP, proving the cookie overrides the IP.

**Takeaway:** when scraping geo-personalized content, don't trust the host's ambient
location — find the mechanism (usually a `location` cookie or header), set it to the
*target* location, and pin it at **every** stage (the content endpoint may take coordinates
while the listing/discovery step still falls back to IP).
