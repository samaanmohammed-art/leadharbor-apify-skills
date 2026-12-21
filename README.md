# leadharbor Apify Agent Skills

Agent skills (agentskills.io format) that teach AI agents when and how to use three pay-per-event Apify Actors by [leadharbor](https://apify.com/leadharbor):

| Skill | What it does | Actor |
|---|---|---|
| `apify-linkedin-jobs` | LinkedIn job listings, no login, pay only for matching jobs ($0.60/1k) | [leadharbor/linkedin-jobs-scraper](https://apify.com/leadharbor/linkedin-jobs-scraper) |
| `apify-youtube-channel-emails` | YouTube creator websites, socials and description emails, logged out ($2.50/1k channels with contacts) | [leadharbor/youtube-channel-contact-finder](https://apify.com/leadharbor/youtube-channel-contact-finder) |
| `apify-google-maps-emails` | Google Maps business leads with MX-checked emails ($1.50/1k, ~$1.64–1.73/1k all-in in search mode) | [leadharbor/google-maps-verified-email-scraper](https://apify.com/leadharbor/google-maps-verified-email-scraper) |

## Install
```bash
npx skills add samaanmohammed-art/leadharbor-apify-skills
```
Works with Claude Code, Codex, Cursor, Gemini CLI, Windsurf, OpenCode and other agentskills.io-compatible agents. You need an Apify account/token (or the Apify MCP server) to run the Actors; each skill quotes cost before running and caps result counts.

## MCP (no skill install needed)
- LinkedIn Jobs: `https://mcp.apify.com?tools=leadharbor/linkedin-jobs-scraper`
- Google Maps Emails: `https://mcp.apify.com?tools=leadharbor/google-maps-verified-email-scraper`
- YouTube Channel Emails: `https://mcp.apify.com?tools=leadharbor/youtube-channel-contact-finder`
- All three in one server: `https://mcp.apify.com?tools=leadharbor/google-maps-verified-email-scraper,leadharbor/linkedin-jobs-scraper,leadharbor/youtube-channel-contact-finder`

## Honest comparisons
- [Google Maps email scrapers](docs/google-maps-emails-comparison.html)
- [LinkedIn jobs scrapers](docs/linkedin-jobs-comparison.html)
- [YouTube channel email scrapers](docs/youtube-channel-emails-comparison.html)

## Disclosure
These skills route to Actors built by the repo author. Prices as published Dec 2026; confirm on the Store pages.
