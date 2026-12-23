# Clay recipe: App Store ASO enrichment with Apple App Store Scraper

Use this to add App Store metadata to app or company rows in Clay: developer, genre, rating and rating count, current version and release date, price, and the App Store link. A second variant pulls recent 1-3 star reviews so you can spot competitor complaints. No Apple API key is needed.

Actor: https://apify.com/ironclad-data/apple-app-store-scraper

## Before you start

- An Apify account and API token (Apify Console → Settings → API & Integrations).
- A Clay table with an **App Store ID or URL** column. Numeric IDs (`389801252`), bundle IDs (`com.burbn.instagram`) and full App Store URLs all work.

## Variant 1: app details (lookup)

1. Add a column → **Enrichments** → **HTTP API**.
2. **Method:** `POST`
3. **Endpoint:** `https://ironclad-data-1--apple-app-store-scraper.apify.actor/apps`
4. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
5. **Body** (JSON). Type `/` in the body editor to insert a Clay column where you see `{{...}}`:

```json
{
  "appIds": ["{{App Store ID or URL}}"],
  "country": "us"
}
```

6. Save the full response, then map fields from `apps[0]`.

### Fields to map (app details)

| Clay column | Response path | Meaning |
| --- | --- | --- |
| App name | `apps[0].name` | App Store name |
| Developer | `apps[0].developer` | Developer / publisher |
| Primary genre | `apps[0].primaryGenre` | Main category |
| Rating | `apps[0].rating` | Average rating (0-5) |
| Rating count | `apps[0].ratingCount` | Number of ratings |
| Current version | `apps[0].version` | Latest version |
| Last updated | `apps[0].currentVersionReleaseDate` | Release date of the current version |
| Price | `apps[0].price` | Price in the storefront currency |
| Free? | `apps[0].isFree` | `true`/`false` |
| Bundle ID | `apps[0].bundleId` | e.g. `com.burbn.instagram` |
| App Store link | `apps[0].appStoreUrl` | Store page |

Example Clay formula: `{{HTTP API}}.apps?.[0]?.rating`

## Variant 2: recent competitor complaints (reviews)

1. Add another **HTTP API** column.
2. **Method:** `POST`
3. **Endpoint:** `https://ironclad-data-1--apple-app-store-scraper.apify.actor/reviews`
4. Same headers as above.
5. **Body:**

```json
{
  "appIds": ["{{App Store ID or URL}}"],
  "country": "us",
  "maxStars": 3,
  "postedWithinDays": 7,
  "maxReviewsPerApp": 25,
  "reviewSort": "mostrecent"
}
```

### Fields to map (reviews)

| Clay column | Response path | Meaning |
| --- | --- | --- |
| Recent complaints | `summary.reviewsEmitted` | Number of 1-3 star reviews returned |
| Latest complaint rating | `reviews[0].rating` | Star rating |
| Latest complaint title | `reviews[0].title` | Review title |
| Latest complaint text | `reviews[0].content` | Review text |
| Complaint app version | `reviews[0].version` | App version reviewed |
| Complaint date | `reviews[0].updatedAt` | ISO-8601 UTC |

Note: the response also contains the app record in `apps`; review records are in `reviews`. Apple's public review feed is sometimes empty for specific apps or countries, in which case `reviews` is an empty list.
