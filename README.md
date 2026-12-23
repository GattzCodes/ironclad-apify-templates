# Ironclad Data Apify workflow templates

Free, plug-and-play templates for the three [Ironclad Data](https://apify.com/ironclad-data) Actors on the Apify Store: importable **n8n workflows**, **Clay HTTP API enrichment recipes**, and an **MCP config** for AI agents.

| Actor | Apify Store | Standby API base URL |
| --- | --- | --- |
| Greenhouse, Lever, Ashby & SmartRecruiters Jobs Scraper | https://apify.com/ironclad-data/multi-ats-jobs-scraper | `https://ironclad-data-1--multi-ats-jobs-scraper.apify.actor` |
| SAM.gov Federal Contracts & RFPs Scraper | https://apify.com/ironclad-data/sam-gov-contracts-scraper | `https://ironclad-data-1--sam-gov-contracts-scraper.apify.actor` |
| Apple App Store Apps, Charts & Reviews Scraper | https://apify.com/ironclad-data/apple-app-store-scraper | `https://ironclad-data-1--apple-app-store-scraper.apify.actor` |

Every template calls the Actor's real-time Standby API and authenticates with **your own** Apify API token (Apify Console → Settings → API & Integrations). The n8n workflows reference an n8n **Header Auth** credential instead of storing the token in the workflow file; the Clay recipes and MCP config use the placeholder `YOUR_APIFY_TOKEN`, which you replace with your own token. Never commit or share a real token.

## Quick start

### n8n workflows (`n8n/`)

| Workflow | What it does |
| --- | --- |
| [multi-ats-daily-hiring-signals.json](n8n/multi-ats-daily-hiring-signals.json) | Daily 08:00 → `POST /jobs` with `postedWithinDays: 7` for company domains (e.g. `stripe.com`, `linear.app`), `ats:slug` values or board URLs → split `jobs` → format `alertLine` → keep only new `jobId`s → post new jobs to Slack (quiet when nothing is new) |
| [sam-gov-daily-rfp-alerts.json](n8n/sam-gov-daily-rfp-alerts.json) | Daily 08:00 → `POST /opportunities` with `postedWithinDays: 7`, NAICS, set-aside and notice-type filters → split `opportunities` → format → keep only new `noticeId`s → post new opportunities to Slack (quiet when nothing is new) |
| [apple-app-store-competitor-reviews.json](n8n/apple-app-store-competitor-reviews.json) | Daily 08:00 → `POST /reviews` with `maxStars: 3` and `postedWithinDays: 7` → split `reviews` → format → keep only new `reviewId`s → post new complaints to Slack (quiet when nothing is new) |

Raw download links: [hiring signals](https://raw.githubusercontent.com/GattzCodes/ironclad-apify-templates/main/n8n/multi-ats-daily-hiring-signals.json) · [SAM.gov RFP alerts](https://raw.githubusercontent.com/GattzCodes/ironclad-apify-templates/main/n8n/sam-gov-daily-rfp-alerts.json) · [App Store complaints](https://raw.githubusercontent.com/GattzCodes/ironclad-apify-templates/main/n8n/apple-app-store-competitor-reviews.json)

Setup (each workflow is plug-and-play apart from two credentials):

1. **Import:** in n8n open the workflow menu → **Import from File** and choose the JSON (or download it from the raw link above).
2. **Apify credential (Header Auth):** open the HTTP Request node. Under **Authentication** choose **Generic Credential Type → Header Auth**, then create a credential named `Apify API token` with **Name** = `Authorization` and **Value** = `Bearer <YOUR_APIFY_TOKEN>`. The token is stored encrypted in n8n and is not part of the workflow JSON.
3. **Slack credential:** open **Post new items to Slack**, connect a Slack credential and choose the channel (default `#alerts`). To deliver by email or webhook instead, replace the Slack node with a Gmail / Send Email node or an HTTP Request node, as described in the *Delivery alternatives* sticky note inside the workflow.
4. Edit the filters in the HTTP Request JSON body, and adjust the schedule time if needed (timezone is under Workflow settings → Timezone).

Behaviour:

- **7-day first window:** every workflow requests the last 7 days (`postedWithinDays: 7`), so the first run returns real results instead of an empty day.
- **Deduplication:** the *Keep only new ...* Code node stores every `jobId` / `noticeId` / `reviewId` it has already forwarded in n8n workflow static data (`$getWorkflowStaticData('global')`), so later daily runs never re-alert on records that were already sent. Entries older than 60 days are pruned. Static data is saved for production (scheduled) runs; manual test runs do not persist it.
- **No-new-results branch:** the **Any new results?** IF node sends new items to Slack and routes "nothing new today" to a **No new results today** NoOp node, so empty days stay quiet.
- Each formatted item has an `alertLine` field ready to use as message text.

### Clay recipes (`clay/`)

| Recipe | What it adds to Clay rows |
| --- | --- |
| [multi-ats-hiring-intent.md](clay/multi-ats-hiring-intent.md) | Matching open jobs, newest role, posting date, salary range, job link. Accepts a Clay `{{company_domain}}` column directly (e.g. `stripe.com`); the Actor auto-detects the ATS board |
| [sam-gov-govcon-leads.md](clay/sam-gov-govcon-leads.md) | Matching federal opportunities, agency, set-aside, deadline, contracting contact |
| [apple-app-store-aso-enrichment.md](clay/apple-app-store-aso-enrichment.md) | App rating, rating count, developer, genre, version, last update; plus recent 1-3 star complaints |

Each recipe lists the endpoint, headers, a JSON body with Clay `{{column}}` placeholders, and the response paths to map into Clay columns.

### MCP config (`mcp/`)

[mcp/mcp-config.json](mcp/mcp-config.json) is a ready-to-paste MCP server config for Claude Desktop, Cursor, Windsurf and other clients. It points at `https://mcp.apify.com` with the three Ironclad Data Actors preloaded as tools (`ironclad-data--multi-ats-jobs-scraper`, `ironclad-data--sam-gov-contracts-scraper`, `ironclad-data--apple-app-store-scraper`). Replace `YOUR_APIFY_TOKEN`. Because these Actors run in Standby mode, each tool takes `method`, `path`, `query` and `body`, for example `{"method": "POST", "path": "/jobs", "body": {...}}`.

## Pricing note

The Actors are billed pay-per-event on Apify and run on your own Apify account, so usage is charged to you according to each Actor's Store pricing. Check the Store pages above for current prices.

## License

[MIT](LICENSE)
