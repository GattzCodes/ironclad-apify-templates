# Clay recipe: GovCon opportunity enrichment with SAM.gov Contracts Scraper

Use this to attach fresh federal contract opportunities to rows in Clay, for example government agencies, primes, or prospect companies matched by capability keyword, NAICS code and state. Each opportunity includes notice type, set-aside, response deadline and the contracting officer's contact details. No SAM.gov API key is needed.

Actor: https://apify.com/ironclad-data/sam-gov-contracts-scraper

## Before you start

- An Apify account and API token (Apify Console → Settings → API & Integrations).
- A Clay table with columns such as **capability keyword**, **NAICS code** and **state**. Any of them can be left out.

## HTTP API column setup

1. Add a column → **Enrichments** → **HTTP API**.
2. **Method:** `POST`
3. **Endpoint:** `https://ironclad-data-1--sam-gov-contracts-scraper.apify.actor/opportunities`
4. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
5. **Body** (JSON). Type `/` in the body editor to insert a Clay column where you see `{{...}}`:

```json
{
  "query": "{{Capability keyword}}",
  "naicsCodes": ["{{NAICS code}}"],
  "states": ["{{State}}"],
  "postedWithinDays": 30,
  "maxOpportunities": 10
}
```

Tips:
- Delete any line whose column is empty for a row, or make sure the column is filled; an empty NAICS or state value can filter out everything.
- Add `"setAsideCodes": ["SBA"]` to limit results to small-business set-asides, or `"noticeTypes": ["o", "k"]` for solicitations only.
- Use `"deadlineWithinDays": 14` to keep only opportunities closing soon.

6. Run the column on a few rows first, then save the full response.

## Response shape

```json
{
  "count": 1,
  "opportunities": [
    {
      "noticeId": "69d880b35037459bb7fc3b3957d43875",
      "solicitationNumber": "75H70127R00001",
      "title": "Fort Yates Pharmacy USP Renovation",
      "noticeType": "Solicitation",
      "department": "HEALTH AND HUMAN SERVICES, DEPARTMENT OF",
      "subTier": "INDIAN HEALTH SERVICE",
      "office": "DIV OF ENGINEERING SVCS - SEATTLE",
      "naicsCodes": [
        "236220"
      ],
      "pscCode": "Y1DA",
      "setAside": "Indian Small Business Economic Enterprise (ISBEE) Set-Aside (DOI only)",
      "setAsideCode": "ISBEE",
      "postedAt": "2026-12-22T20:18:40Z",
      "updatedAt": "2026-12-22T20:18:40Z",
      "responseDeadline": "2027-01-26T21:00:00Z",
      "placeOfPerformanceCity": "Fort Yates",
      "placeOfPerformanceState": "ND",
      "placeOfPerformanceCountry": "UNITED STATES",
      "pointOfContactName": "Jong Kim",
      "pointOfContactEmail": "jong.kim@ihs.gov",
      "pointOfContactPhone": "2066190638",
      "isActive": true,
      "uiUrl": "https://sam.gov/opp/69d880b35037459bb7fc3b3957d43875/view",
      "descriptionText": null,
      "attachmentCount": 11,
      "scrapedAt": "2026-12-23T10:06:09Z"
    }
  ],
  "summary": {
    "stats": {
      "totalMatchingOnSamGov": 86,
      "searchPagesFetched": 1,
      "opportunitiesScanned": 86,
      "opportunitiesEnriched": 3,
      "opportunitiesMatched": 1,
      "opportunitiesEmitted": 1,
      "rejectedByFilter": {
        "postedWithinDays": 69
      },
      "httpRequests": 7,
      "httpRetries": 0,
      "detailFailures": 0,
      "durationSecs": 0.195,
      "finishedAt": "2026-12-23T10:06:10Z"
    },
    "departmentsResolved": [],
    "warnings": [],
    "stoppedReason": "max_opportunities_reached",
    "charging": {
      "pricingModel": "pay-per-event",
      "maxTotalChargeUsd": 18.791578,
      "chargedEvents": {
        "actor-start": 0,
        "opportunity-scraped": 1
      },
      "simulatedEvents": null,
      "chargeLimitReached": false
    }
  },
  "durationMs": 218
}
```

## Fields to map into Clay columns

| Clay column | Response path | Meaning |
| --- | --- | --- |
| Matching opportunities | `count` | Number of opportunities returned |
| Opportunity title | `opportunities[0].title` | Newest matching notice |
| Notice type | `opportunities[0].noticeType` | Solicitation, Sources Sought, etc. |
| Agency | `opportunities[0].department` / `opportunities[0].subTier` | Department and sub-agency |
| NAICS | `opportunities[0].naicsCodes` | NAICS codes on the notice |
| Set-aside | `opportunities[0].setAside` | Set-aside description |
| Posted | `opportunities[0].postedAt` | ISO-8601 UTC |
| Response deadline | `opportunities[0].responseDeadline` | When offers are due |
| Place of performance | `opportunities[0].placeOfPerformanceCity`, `opportunities[0].placeOfPerformanceState` | Where the work is done |
| Contact name | `opportunities[0].pointOfContactName` | Contracting contact |
| Contact email | `opportunities[0].pointOfContactEmail` | Contracting contact email |
| Contact phone | `opportunities[0].pointOfContactPhone` | Contracting contact phone |
| SAM.gov link | `opportunities[0].uiUrl` | Link to the notice |
| Solicitation number | `opportunities[0].solicitationNumber` | Solicitation number |

Example Clay formula: `{{HTTP API}}.opportunities?.[0]?.responseDeadline`

Always verify details on the linked SAM.gov page before bidding or contacting anyone.
