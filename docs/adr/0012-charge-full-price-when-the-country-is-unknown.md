# Charge full price when the request does not carry a country

Purchasing-power prices depend on the buyer's country. `resolveCountry` takes it only from the dev override or Cloudflare's `CF-IPCountry` header, and when neither is there the buyer pays full price. We accept overcharging a learner who reaches us without the header, because otherwise the course list, the purchase page and every lesson page for a discounted purchase would wait on a network call to learn the country.

## Considered Options

- **Look up the first `X-Forwarded-For` address on ip-api.com's free endpoint.** This is what we did before. Rejected: it put a network call in front of every page that needs the country, and the free endpoint is plain HTTP and limited to 45 requests a minute.
- **Bundle a MaxMind GeoLite2 database.** Rejected: it needs a licence key, a download of tens of megabytes, and an update every month.
