# Ironclad Data — Apify Workflow Templates (n8n, Clay & MCP)

Free, plug-and-play **n8n workflows**, **Clay enrichment recipes**, and **MCP configs** powered by the 5 live [Ironclad Data](https://apify.com/ironclad-data) Actors on Apify Store.

## Live Actors

| Actor | Apify Store | Standby API Base URL |
| --- | --- | --- |
| **LinkedIn Ad Library & B2B Competitor Ads Scraper** | [apify.com/ironclad-data/linkedin-ad-library-scraper](https://apify.com/ironclad-data/linkedin-ad-library-scraper) | `https://ironclad-data-1--linkedin-ad-library-scraper.apify.actor` |
| **Greenhouse, Lever, Ashby & SmartRecruiters Jobs Scraper** | [apify.com/ironclad-data/multi-ats-jobs-scraper](https://apify.com/ironclad-data/multi-ats-jobs-scraper) | `https://ironclad-data-1--multi-ats-jobs-scraper.apify.actor` |
| **SAM.gov Federal Contracts & RFPs Scraper** | [apify.com/ironclad-data/sam-gov-contracts-scraper](https://apify.com/ironclad-data/sam-gov-contracts-scraper) | `https://ironclad-data-1--sam-gov-contracts-scraper.apify.actor` |
| **Apple App Store ASO, Charts & Review Intelligence** | [apify.com/ironclad-data/apple-app-store-scraper](https://apify.com/ironclad-data/apple-app-store-scraper) | `https://ironclad-data-1--apple-app-store-scraper.apify.actor` |
| **SEC Form D Startup Funding Leads Scraper** | [apify.com/ironclad-data/sec-form-d-funding-scraper](https://apify.com/ironclad-data/sec-form-d-funding-scraper) | `https://ironclad-data-1--sec-form-d-funding-scraper.apify.actor` |

All 5 Actors run with **Limited Permissions**, require **zero third-party API keys or proxies**, use **Pay-Per-Event** pricing with tiered plan discounts, and support **real-time Standby / MCP** (no `actor-start` fee on Standby/MCP requests).

---

## n8n Workflows (`n8n/`)

Import any file via **n8n → Workflow Menu → Import from File** and add your Apify token as a **Header Auth** credential (`Authorization: Bearer <YOUR_APIFY_TOKEN>`).

| Workflow File | What It Automates |
| --- | --- |
| [`n8n/linkedin-ad-library-competitor-alerts.json`](n8n/linkedin-ad-library-competitor-alerts.json) | **NEW:** Weekly LinkedIn Ad Library competitor monitor → deduplication → Google Sheets + Slack alerts |
| [`n8n/sam-gov-naics-rfp-llm-fit-alerts.json`](n8n/sam-gov-naics-rfp-llm-fit-alerts.json) | Weekday SAM.gov NAICS RFP monitor → deduplication → LLM fit scoring (1–10 + tier + rationale) → Google Sheets + Slack alerts |
| [`n8n/sec-form-d-funded-startups-to-sheets.json`](n8n/sec-form-d-funded-startups-to-sheets.json) | Weekday SEC Form D newly funded operating startups ($1M+, pooled funds excluded) → deduplication → Google Sheets + Slack alerts |
| [`n8n/multi-ats-hiring-surge-and-form-d-signals.json`](n8n/multi-ats-hiring-surge-and-form-d-signals.json) | Combined B2B buying-intent pipeline: SEC Form D newly funded startups → live Multi-ATS open-role check → Google Sheets intent table |
| [`n8n/multi-ats-daily-hiring-signals.json`](n8n/multi-ats-daily-hiring-signals.json) | Daily Greenhouse/Lever/Ashby/SmartRecruiters hiring-signal alerts → deduplication → Slack |
| [`n8n/sam-gov-daily-rfp-alerts.json`](n8n/sam-gov-daily-rfp-alerts.json) | Daily SAM.gov NAICS & set-aside RFP alerts → deduplication → Slack |
| [`n8n/apple-app-store-competitor-reviews.json`](n8n/apple-app-store-competitor-reviews.json) | Daily Apple App Store 1–3 star competitor pain-point review alerts → deduplication → Slack |

---

## Clay Enrichment Recipes (`clay/`)

| Recipe File | Use Case |
| --- | --- |
| [`clay/linkedin-ad-library-competitor-intel.md`](clay/linkedin-ad-library-competitor-intel.md) | **NEW:** Enrich target accounts with live LinkedIn Ad Library creatives, headlines, landing pages, active days & EU impressions |
| [`clay/sec-form-d-startup-funding-enrichment.md`](clay/sec-form-d-startup-funding-enrichment.md) | Enrich Clay tables with fresh SEC Form D funding rounds, amount raised, and executive names |
| [`clay/multi-ats-hiring-intent.md`](clay/multi-ats-hiring-intent.md) | Enrich target accounts with open roles and recent hiring velocity across 4 ATS platforms |
| [`clay/sam-gov-govcon-leads.md`](clay/sam-gov-govcon-leads.md) | Pull active federal solicitations and contracting officer contacts into Clay |
| [`clay/apple-app-store-aso-enrichment.md`](clay/apple-app-store-aso-enrichment.md) | Enrich mobile apps with ASO metadata, ratings, versions, pricing, and negative-review pain points |

---

## AI Agents / MCP Config (`mcp/`)

Copy [`mcp/mcp-config.json`](mcp/mcp-config.json) into Claude Desktop, Cursor, or Windsurf and replace `YOUR_APIFY_TOKEN` to load all 5 Ironclad Data Actors as native MCP tools in one step.

---

## Ready-to-Run Apify Store Task Examples

- **LinkedIn Ad Library:** [B2B SaaS Competitor LinkedIn Ads (Stripe, HubSpot, Datadog)](https://apify.com/ironclad-data/linkedin-b2b-saas-competitor-ads) · [AI & Developer Tools LinkedIn Ads (Keyword Search)](https://apify.com/ironclad-data/linkedin-ai-devtools-ads-keyword) · [EU B2B LinkedIn Ads with Impressions & Targeting Disclosures](https://apify.com/ironclad-data/linkedin-eu-b2b-ads-impressions-targeting)
- **Multi-ATS Jobs:** [AI & Engineering Jobs at Top Tech Companies](https://apify.com/ironclad-data/ai-engineering-jobs-top-tech-companies) · [Remote Sales & GTM Hiring Signals](https://apify.com/ironclad-data/remote-sales-gtm-hiring-signals) · [Daily New Tech Job Postings (24h)](https://apify.com/ironclad-data/daily-new-tech-hiring-delta-feed)
- **SAM.gov Contracts:** [Active Federal IT & Cybersecurity RFPs](https://apify.com/ironclad-data/active-federal-it-cybersecurity-rfps) · [Small Business & 8(a) Set-Aside Contracts](https://apify.com/ironclad-data/small-business-8a-set-aside-contracts) · [AI, Cloud & Software Solicitations](https://apify.com/ironclad-data/ai-cloud-software-federal-solicitations)
- **Apple App Store ASO:** [US Top Free Productivity Apps & ASO Metadata](https://apify.com/ironclad-data/us-top-free-productivity-apps-aso) · [1–3 Star Pain-Point & Version Review Audit](https://apify.com/ironclad-data/competitor-negative-review-pain-point-audit) · [ASO Keyword Search & Pricing Benchmarks](https://apify.com/ironclad-data/aso-keyword-search-pricing-benchmarks)
- **SEC Form D Funding:** [Newly Funded Tech & AI Startups ($1M+)](https://apify.com/ironclad-data/newly-funded-tech-ai-startups-1m-plus) · [New Operating Startup Seed/Series A Offerings](https://apify.com/ironclad-data/new-operating-startup-seed-series-a-offerings) · [CA & NY Newly Funded Startups](https://apify.com/ironclad-data/california-new-york-funded-startups-form-d)

- **TikTok Creative Center Top Ads:** [DTC E-Commerce & Beauty Winning Ads (US)](https://apify.com/ironclad-data/tiktok-dtc-ecommerce-winning-ads) · [Mobile App Install & SaaS Top Ads (US/GB)](https://apify.com/ironclad-data/tiktok-app-install-saas-top-ads) · [EU & UK High-CTR Brand Ads (DE/FR/GB)](https://apify.com/ironclad-data/tiktok-eu-uk-high-ctr-brand-ads)
  - n8n workflow: [`n8n/tiktok-ad-library-winning-ads-tracker.json`](n8n/tiktok-ad-library-winning-ads-tracker.json)
  - Clay recipe: [`clay/tiktok-ad-library-brand-intel.md`](clay/tiktok-ad-library-brand-intel.md)

## License

MIT — see [LICENSE](LICENSE).
