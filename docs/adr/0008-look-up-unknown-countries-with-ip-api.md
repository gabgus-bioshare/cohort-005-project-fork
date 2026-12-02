---
status: deprecated
---

# Look up a buyer's country with ip-api.com when the request does not carry one

> **Deprecated.** We no longer do this. `resolveCountry` reads only the dev override and the `CF-IPCountry` header, and a buyer whose country is unknown pays full price, so no page waits on a network call to learn the country. This record is kept so the lookup is not added back without weighing the costs below.

Purchasing-power prices depend on the buyer's country. Behind Cloudflare the request carries it in the `CF-IPCountry` header, but not every request comes through Cloudflare. We used to fill that gap by looking up the first `X-Forwarded-For` address on ip-api.com's free endpoint, falling back to full price only if that lookup failed.

## Why it was dropped

The course list, the purchase page and every lesson page for a discounted purchase could wait on that network call, and the free endpoint is plain HTTP and limited to 45 requests a minute. The cost of dropping it: a learner who reaches us without `CF-IPCountry` pays full price, even if purchasing-power pricing was meant for them.

## Alternatives still rejected

- **Bundle a MaxMind GeoLite2 database.** It needs a licence key, a download of tens of megabytes, and an update every month.
