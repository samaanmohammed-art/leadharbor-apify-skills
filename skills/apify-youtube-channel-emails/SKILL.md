---
name: apify-youtube-channel-emails
description: Get YouTube creators' websites, social links (X, Instagram, TikTok, Facebook, LinkedIn, Discord, Telegram, Patreon, Reddit) and any email written in the channel description, from public About pages, logged out. Use when the user has a list of YouTube channels and wants contact details for influencer outreach, sponsorships or creator lists via Apify. Requires an Apify account/token or Apify MCP.
author: leadharbor
author_url: https://apify.com/leadharbor
metadata:
  keywords: [youtube, creator emails, influencer outreach, sponsorships, social links, apify, mcp]
  category: data-extraction
---

# YouTube Channel Email Scraper (leadharbor)

Actor: `leadharbor/youtube-channel-contact-finder` — https://apify.com/leadharbor/youtube-channel-contact-finder
MCP: `https://mcp.apify.com?tools=leadharbor/youtube-channel-contact-finder`

## When to use
- "Get contact details for these 50 YouTube channels"
- Building a sponsorship or influencer outreach sheet from a known channel list
- Cleaning a creator list: which channels publish any contact at all
Do NOT use to discover channels by keyword (this Actor takes channels you already have), and do NOT promise the hidden "View email address" business email: this Actor reads public pages logged out and does not unlock it.

## Cost (quote this before running)
- $2.50 per 1,000 channels where at least one website, social link or email was found, plus $0.001 per run start.
- Channels with no public contacts, and channels that cannot be read, are returned and not charged.
- Math: 100 channels ≈ $0.25 at most. 1,000 channels ≈ $2.50 at most.

## Canonical input (verified against the live Actor, 21 Dec 2026)
```json
{
  "channels": ["@mkbhd", "https://www.youtube.com/@veritasium", "https://www.youtube.com/channel/UCBJycsmduvYEL83R_U4JriQ"]
}
```
- `channels` — required, 1 to 200 per run: @handle, handle, or channel link. Duplicates are removed. Split bigger lists into runs of 200.

## Output (one row per channel; fields verified 21 Dec 2026)
`channel, channelId, title, subscribers, website, socials, emailsInDescription, links, contactsFound, error`
- `socials` is an object keyed by platform, e.g. `{"x": "...", "instagram": "..."}`.
- `emailsInDescription` lists only emails the creator wrote in the description. Never invent or guess an email.
- `contactsFound: false` rows were not charged.

## How to run
- MCP: connect `https://mcp.apify.com?tools=leadharbor/youtube-channel-contact-finder` and call the Actor tool with the input above.
- API: `POST https://api.apify.com/v2/acts/leadharbor~youtube-channel-contact-finder/run-sync-get-dataset-items` with `Authorization: Bearer <APIFY_TOKEN>` and the JSON input as body.

## Failure modes
- `error` filled: the channel does not exist, is terminated, or YouTube refused the page; retry later or check the handle.
- No email but socials present: the creator did not publish an email; use the website or socials for outreach.
- Auth error: token missing/invalid; ask the user for their Apify token, never hard-code one.

## Disclosure
This skill routes to an Actor built by its author (leadharbor). Prices are the Actor's published pay-per-event prices as of Dec 2026; confirm on the Store page before large runs.
