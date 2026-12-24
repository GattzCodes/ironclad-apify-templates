# Clay Recipe: LinkedIn Ad Library Competitor Ad Intelligence

Enrich any target account or competitor list in Clay with live **LinkedIn Ad Library** creatives, headlines, CTAs, landing pages, active run days, and EU/UK impressions & targeting disclosures — **no LinkedIn login or proxy required**.

- **Actor:** [LinkedIn Ad Library & B2B Competitor Ads Scraper](https://apify.com/ironclad-data/linkedin-ad-library-scraper)
- **Standby Endpoint:** `POST https://ironclad-data-1--linkedin-ad-library-scraper.apify.actor/search`
- **Cost:** Pay-per-event (`$0.002` per ad returned on Free down to `$0.0014` on Gold+; **zero `actor-start` fee** on Standby calls).

## Step-by-step in Clay

1. In your Clay table, click **Add Column → Add Enrichment → HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint** to:
   `https://ironclad-data-1--linkedin-ad-library-scraper.apify.actor/search`
4. Add **Headers**:
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
5. Set **Body** to JSON (insert your Clay company name column with `/`):

```json
{
  "advertisers": ["{{Company Name}}"],
  "countries": ["US"],
  "dateOption": "last-30-days",
  "maxAds": 5,
  "includeDetails": true
}
```

6. Run on 1 test row, then map these output fields into Clay columns:
   - `count` — Number of active LinkedIn ads found (strong paid-spend buying signal!)
   - `items[0].adFormat` — Primary creative format (Single Image, Video, Document, Message)
   - `items[0].headline` — Active ad headline
   - `items[0].adCopy` — Active ad messaging / value proposition
   - `items[0].cta` — Call to action
   - `items[0].landingPageUrl` — Destination landing page URL
   - `items[0].paidBy` — Disclosed paying entity
   - `items[0].activeDays` — Active run duration in days (where disclosed, e.g. EU/UK)
   - `items[0].impressionsRange` — Disclosed impressions bucket (EU/UK)
   - `items[0].adUrl` — Direct LinkedIn Ad Library link

## Pro Tip: Build a High-Intent Agency Prospecting Table

Combine **SEC Form D Startup Funding** + **Multi-ATS Hiring Signals** + **LinkedIn Ad Library**:
1. Pull newly funded B2B startups ($1M+) from `sec-form-d-funding-scraper`.
2. Check if they are running active LinkedIn ads via `linkedin-ad-library-scraper` (`count > 0`).
3. Pitch performance marketing / landing-page CRO to funded teams already spending on LinkedIn Ads.
