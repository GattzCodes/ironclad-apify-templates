# Clay Recipe: SEC Form D Startup Funding Enrichment

Enrich any company list in Clay with live **SEC EDGAR Form D** funding rounds, amount raised, investor counts, and executive names — no SEC API key required, with hedge/PE/VC pooled funds excluded automatically.

- **Actor:** [SEC Form D Startup Funding Leads Scraper](https://apify.com/ironclad-data/sec-form-d-funding-scraper)
- **Standby Endpoint:** `POST https://ironclad-data-1--sec-form-d-funding-scraper.apify.actor/search`
- **Cost:** Pay-per-event (`$0.0025` per filing returned on Free down to `$0.00175` on Gold+; **zero `actor-start` fee** on Standby calls).

## Step-by-step in Clay

1. In your Clay table, click **Add Column → Add Enrichment → HTTP API**.
2. Set **Method** to `POST`.
3. Set **Endpoint** to:
   `https://ironclad-data-1--sec-form-d-funding-scraper.apify.actor/search`
4. Add **Headers**:
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
5. Set **Body** to JSON (insert your Clay company name column with `/`):

```json
{
  "query": "{{Company Name}}",
  "daysBack": 365,
  "excludePooledFunds": true,
  "maxResults": 3
}
```

6. Run on 1 test row, then map these output fields into Clay columns:
   - `filings[0].filingDate` — Most recent Form D filing date
   - `filings[0].totalAmountSold` — Dollars raised so far
   - `filings[0].totalOfferingAmount` — Total target round size
   - `filings[0].totalNumberAlreadyInvested` — Investor count
   - `filings[0].leadExecutiveName` — Founder / Executive Officer name
   - `filings[0].leadExecutiveRole` — Executive role
   - `filings[0].industryGroup` — SEC industry group
   - `filings[0].secFilingUrl` — Direct SEC EDGAR filing link

## Pro Tip: Pair with Multi-ATS Hiring Intent

Add a second HTTP API enrichment calling our [Multi-ATS Jobs Scraper](https://apify.com/ironclad-data/multi-ats-jobs-scraper) (`POST https://ironclad-data-1--multi-ats-jobs-scraper.apify.actor/jobs`) to flag startups that **just raised $1M+ AND are actively hiring** right now.
