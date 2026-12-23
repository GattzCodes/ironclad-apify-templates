# Clay recipe: hiring-intent enrichment with Multi-ATS Jobs Scraper

Use this to add a hiring signal to company rows in Clay: how many matching roles a company has open, the newest matching role, when it was posted, and its salary range. The recipe calls the Actor's real-time Standby API, so each row gets an answer in a few seconds.

Actor: https://apify.com/ironclad-data/multi-ats-jobs-scraper

## Before you start

- An Apify account and API token (Apify Console → Settings → API & Integrations).
- A Clay table with one row per company, with a **company domain** column such as `stripe.com` (the easiest option, see the domain variant below) or a **job board URL** column (Greenhouse, Lever, Ashby or SmartRecruiters), for example `https://boards.greenhouse.io/stripe`. If you only have `ats:slug` values such as `lever:palantir`, use the `ats:slug` variant below.

## HTTP API column setup

1. Add a column → **Enrichments** → **HTTP API**.
2. **Method:** `POST`
3. **Endpoint:** `https://ironclad-data-1--multi-ats-jobs-scraper.apify.actor/jobs`
4. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
5. **Body** (JSON). Type `/` in the body editor to insert a Clay column where you see `{{...}}`:

```json
{
  "boardUrls": ["{{Job board URL}}"],
  "keywords": ["{{Target role keyword}}"],
  "postedWithinDays": 30,
  "maxJobsPerCompany": 25
}
```

Variant when your table has a **company domain** column (most Clay company tables do). The Actor probes Greenhouse, Ashby, Lever and SmartRecruiters in parallel and uses the board that hosts that company's jobs:

```json
{
  "companies": ["{{company_domain}}"],
  "keywords": ["{{Target role keyword}}"],
  "postedWithinDays": 30,
  "maxJobsPerCompany": 25
}
```

Domains like `stripe.com`, `https://linear.app` or `www.figma.com` all work. If no supported board is found for a domain, the response still succeeds with `count: 0` and a per-domain note in `summary.warnings`; detected boards are listed in `summary.domainDetections`.

Variant when you store `ats:slug` instead of a URL:

```json
{
  "companies": ["{{ATS and slug}}"],
  "keywords": ["{{Target role keyword}}"],
  "postedWithinDays": 30,
  "maxJobsPerCompany": 25
}
```

Tips:
- Remove the `keywords` line to count all open roles.
- Change `postedWithinDays` to `7` to focus on brand-new openings.
- Leave `{{Target role keyword}}` empty only if you remove the `keywords` line; an empty keyword matches nothing useful.

6. Run the column on a few rows first, then save the full response.

## Response shape

```json
{
  "count": 25,
  "jobs": [
    {
      "companyName": "Anthropic",
      "title": "Enforcement Lead, Agentic Alignment and Frontier Technical Harms",
      "department": "Safeguards (Trust & Safety)",
      "location": "Boston, MA; New York City, NY; ...",
      "isRemote": false,
      "salaryMin": 245000,
      "salaryMax": 285000,
      "salaryCurrency": "USD",
      "postedAt": "2026-12-22T05:15:37Z",
      "jobUrl": "https://job-boards.greenhouse.io/anthropic/jobs/5514581008"
    }
  ],
  "summary": { "stats": {}, "companies": [], "invalidInputs": [], "stoppedReason": "completed" },
  "durationMs": 1198
}
```

## Fields to map into Clay columns

Add a formula column for each field you want (path shown from the saved HTTP response):

| Clay column | Response path | Meaning |
| --- | --- | --- |
| Matching open jobs | `count` | Number of jobs returned after filters (hiring volume) |
| Newest role title | `jobs[0].title` | Most recent matching posting |
| Newest role department | `jobs[0].department` | Department of that posting |
| Newest role location | `jobs[0].location` | Location text |
| Newest role posted | `jobs[0].postedAt` | ISO-8601 UTC posting date |
| Salary min / max | `jobs[0].salaryMin`, `jobs[0].salaryMax` | Parsed salary range, if available |
| Salary currency | `jobs[0].salaryCurrency` | e.g. `USD` |
| Job link | `jobs[0].jobUrl` | Link to the posting |
| Remote? | `jobs[0].isRemote` | `true`/`false` |
| Board status | `summary.companies` | Per-company status (`ok`, `empty`, `not_found`, `error`), useful to catch wrong URLs |

Example Clay formula for the newest title: `{{HTTP API}}.jobs?.[0]?.title`

## Example hiring-intent rule

Flag a company as "hiring now" when `count >= 3` and `jobs[0].postedAt` is within the last 14 days, then route those rows to your outbound sequence.
