---
name: apify-google-maps-emails
description: Extract local business leads with MX-checked emails, phones and owner details from Google Maps for outreach lists. Use when the user asks for business emails by city/category, local lead generation, agency prospecting lists, or Google Maps leads with contact details via Apify. Requires an Apify account/token or Apify MCP.
author: leadharbor
author_url: https://apify.com/leadharbor
metadata:
  keywords: [google maps, leads, business emails, local seo, outreach, apify, mcp]
  category: data-extraction
---

# Google Maps Email Extractor (leadharbor)

Actor: `leadharbor/google-maps-verified-email-scraper` — https://apify.com/leadharbor/google-maps-verified-email-scraper
MCP: `https://mcp.apify.com?tools=leadharbor/google-maps-verified-email-scraper`

## When to use
- "Get me dentists in New York with email addresses"
- Agency/freelancer prospecting lists by category + city
- Enriching a local business list with contact emails/phones
Do NOT use for personal/consumer emails — this returns business contact details from public listings.

## Cost (quote this before running)
- $1.50 per 1,000 leads. Search mode also runs a Google Maps search Actor billed separately by Apify: roughly **$1.64–$1.73 per 1,000 all-in**.
- Math: 100 leads ≈ $0.15–$0.17. 1,000 leads ≈ $1.64–$1.73 all-in. Always set a result cap and quote worst case first.

## Canonical input (verified against the live Actor, 19 Dec 2026)
```json
{
  "searchTerms": ["dentist"],
  "location": "New York, NY",
  "maxResults": 100,
  "onlyWithEmail": true,
  "verifyEmails": true
}
```
- `searchTerms` — business type/category terms to search on Google Maps.
- `location` — city/area, e.g. `"New York, NY"`.
- `maxResults` — hard cap; always set it and quote worst-case cost first.
- `onlyWithEmail` — return only businesses with an email (recommended for outreach lists).
- `verifyEmails` — MX-check found emails and report `emailStatus`.

## Output (flat rows, one per business; verified fields, 19 Dec 2026)
- `allEmails` — MX-checked email addresses found for the business.
- `emailStatus` — `valid`, `risky-role`, `invalid`, or `unverified` (check off or lookup failed). With `onlyWithEmail` and `verifyEmails` on, a business whose only address is `invalid` is not delivered or charged.
- `contactName` / `contactRole` — named contact/owner and role where available.
- `mapsUrl` — Google Maps listing URL; `placeId` — Google place identifier.
Plus business listing details (name, phone, website, address, category) where available.
MX-checked means the email domain accepts mail; it does not guarantee a specific inbox is monitored. Prefer `emailStatus: "valid"` rows for outreach; treat `risky-role` with care and drop `invalid`. Never invent emails or owners.

## How to run
- MCP: connect `https://mcp.apify.com?tools=leadharbor/google-maps-verified-email-scraper` and call the Actor tool with the input above.
- API: `POST https://api.apify.com/v2/acts/leadharbor~google-maps-verified-email-scraper/run-sync-get-dataset-items` with `Authorization: Bearer <APIFY_TOKEN>` and the JSON input as body.

## Failure modes
- Low email rate: many businesses don't publish emails; a test on 18 Dec 2026 showed ~45% of listings with email (before dead-domain rows were dropped). Widen category/city or accept phone/website-only rows.
- 0 results: check `searchTerms` wording and `location` format (e.g. "New York, NY"); try a broader category or nearby city.
- Auth error: ask the user for their Apify token; never hard-code one.
- Compliance: remind the user to follow local outreach/privacy law (GDPR/CAN-SPAM etc.) before emailing.

## Disclosure
This skill routes to an Actor built by its author (leadharbor). Prices are the Actor's published pay-per-event prices as of Dec 2026; confirm on the Store page before large runs.
