# Clay Recipe: TikTok Creative Center Winning-Ad & Landing-Page Brand Intelligence

Use **`ironclad-data/tiktok-creative-center-ads-scraper`** inside Clay to discover high-CTR TikTok DTC/app advertisers, extract their live landing page domains, and enrich decision-makers for agency outbound.

## 1. Pull Winning TikTok Ads via Clay HTTP API Column (or Apify Integration)

- **Endpoint:** `POST https://api.apify.com/v2/acts/ironclad-data~tiktok-creative-center-ads-scraper/run-sync-get-dataset-items?token={{APIFY_TOKEN}}`
- **Body:**
```json
{
  "countries": ["US"],
  "industries": ["Beauty & Personal Care", "E-Commerce (Non-app)"],
  "objectives": ["Conversions", "Product sales"],
  "periodDays": "30",
  "sortBy": "ctr",
  "maxItems": 30,
  "enrichDetails": true
}
```

## 2. Map Columns in Clay

| Clay Column | JSON Path | Use |
| --- | --- | --- |
| `Landing Domain` | `landingPageDomain` | Primary key for Clay Company Enrichment |
| `Landing URL` | `landingPageUrl` | Inspect funnel/UTM offer angle |
| `Ad Copy` | `adTitle` | Personalize outreach around active creative hook |
| `CTR Benchmark` | `ctr` | Filter for top-performing creatives |
| `Likes` | `likeCount` | Engagement signal |
| `Industry` | `industryName` | Segment by vertical |
| `Video MP4` | `videoUrl` | Creative swipe-file reference |

## 3. Enrich & Outbound

1. **Enrich Company** using `landingPageDomain` (headcount, Shopify/tech stack, revenue).
2. **Find People** at the company: *Head of Growth*, *VP Marketing*, *Paid Social Manager*, or *Founder*.
3. **Claygent / AI Personalization:** Reference their active TikTok creative hook (`adTitle`) and landing page (`landingPageUrl`) in your outreach.
