# WLW Scraper

Extract structured data from [wlw.de](https://wlw.de) — wlw.de — the leading DACH B2B supplier directory — and extract phone number, address, and website for each matching supplier. No browser or proxy needed. Supports incremental runs to detect new and changed listings.

**[WLW Scraper on Apify →](https://apify.com/blackfalcondata/wlw-scraper?fpr=1h3gvi)**

---

## Key features

**Search with filters** — Search by keyword and location.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired across runs. Build audit trails of how listings evolve over time.

**Result cap** — Stop after N listings (up to 100.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from wlw.de on a schedule. Export to CSV, JSON, or directly to your database.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from wlw.de.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "Pumpen",
  "maxResults": 30
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Keyword to search for suppliers (e.g. "Pumpen", "Werkzeugmaschinen"). Use JSON array for multiple queries. |
| `startUrls` | array | — | Direct wlw.de search URLs to scrape. |
| `maxResults` | integer | `0` | Maximum number of companies to return (0 = unlimited). |
| `maxPages` | integer | `0` | Maximum search result pages to scrape per query (0 = unlimited, ~30 companies/page). |
| `incrementalMode` | boolean | `false` | Track new, updated, and removed companies across runs. Requires stateKey. |
| `stateKey` | string | — | Stable identifier for the tracked search universe (e.g. "pumpen-de"). |
| `emitUnchanged` | boolean | `false` | When incremental, also emit companies that haven't changed. |
| `emitExpired` | boolean | `false` | When incremental, also emit companies no longer found in search results. |

---

## Output fields

Every listing returns the same 41-field schema. Missing values are `null` — never omitted.

- `listingId`
- `listingKey`
- `companyId`
- `uuid`
- `slug`
- `name`
- `description`
- `city`
- `street`
- `zipcode`
- `countryCode`
- `latitude`
- `longitude`
- `homepage`
- `phoneNumber`
- `emailExisting`
- `foundingYear`
- `employeeCount`
- `certificatesCount`
- `supplierTypes`
- `distributionArea`
- `averageResponseTime`
- `responseRate`
- `isCustomer`
- `logoUrl`
- `portfolioProductCount`
- `productCount`
- `epId`
- `profileUrl`
- `sourceUrl`
- `searchQuery`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `trackedHash`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `expiredAt`
- `stateKey`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "9a5d1b0bd4aa5542ac371840285780e5660e009ab8d41ad4cb059ef1fecdd665",
  "listingKey": "der-kaffeemann-gmbh-1017029",
  "companyId": 1017029,
  "uuid": "00505682-f25b-1ee9-bd91-d2a9b39497fb",
  "slug": "der-kaffeemann-gmbh-1017029",
  "name": "Der Kaffeemann GmbH",
  "description": "Wir schließen Versorgungslücken -  seit über 50 Jahren bringen wir Kaffeegenuss, Kaltgetränke und Snacks in NRW an den Arbeitsplatz und überall dorthin, wo eine professionelle Lösu…",
  "city": "Solingen",
  "street": "Lindgesfeld 20",
  "zipcode": "42653",
  "countryCode": "DE",
  "latitude": 51.2040693
}
```

*Truncated — full records contain 41 fields. See Output fields for the complete schema.*

**[Try WLW Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/wlw-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.00005 |
| Result | $0.0015 |

See the [actor on Apify](https://apify.com/blackfalcondata/wlw-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape wlw.de?**
Use this actor on Apify to extract structured data from wlw.de. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get wlw.de data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape wlw.de?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check wlw.de's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://apify.com/blackfalcondata/stepstone-scraper?fpr=1h3gvi) — Job listings from 18 European portals
- [Indeed Job Scraper](https://apify.com/blackfalcondata/indeed-job-scraper?fpr=1h3gvi) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://apify.com/blackfalcondata/glassdoor-job-scraper?fpr=1h3gvi) — Glassdoor listings with company ratings
- [Arbeitsagentur Scraper](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Germany's official job portal (1M+ listings)
- [SEEK Scraper](https://apify.com/blackfalcondata/seek-scraper?fpr=1h3gvi) — Australia & NZ's largest job board
- [Naukri Scraper](https://apify.com/blackfalcondata/naukri-scraper?fpr=1h3gvi) — India's largest job portal

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [WLW Scraper](https://apify.com/blackfalcondata/wlw-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 04*
