# LeadAssist — Google Maps Leads

An n8n workflow that scrapes business leads from Google Maps via Apify and appends them to a Google Sheet.

## How it works

1. **Trigger** — Manual trigger (`When clicking 'Execute workflow'`)
2. **Crawl** — Calls the Apify Google Places crawler with configurable search terms and location
3. **Fetch results** — Retrieves the scraped data from Apify's dataset API
4. **Filter** — Keeps only businesses that have either a website OR phone number
5. **Store** — Appends or updates lead records in a Google Sheet

## Configuration

### Apify API

Edit the `HTTP Request` node to set your Apify token and search parameters:

```json
{
  "searchStringsArray": ["dentist"],
  "locationQuery": "New York, USA",
  "maxCrawledPlacesPerSearch": 20
}
```

- `searchStringsArray` — Business types to search for (e.g., `["dentist", "plumber"]`)
- `locationQuery` — City, region, or country
- `maxCrawledPlacesPerSearch` — Max results per search term

### Google Sheets

Update the `Append or update row in sheet` node:

- Set your **Document ID** (from the sheet URL)
- Set your **Sheet/GID** name
- Ensure your OAuth2 credentials are configured in n8n

### Filter logic

The `If` node keeps records where `website` OR `phone` is not empty — businesses with no contact info are skipped.

## Output columns

| Column  | Source field    |
|---------|-----------------|
| Name    | `title`         |
| Category| `categoryName`  |
| Website | `website`       |
| Phone   | `phone`         |
| Address | `address`       |

## Setup

1. Import `LeadAssist - Google Maps Leads.json` into your n8n instance
2. Add your Apify API token to the `HTTP Request` node
3. Configure Google Sheets OAuth2 credentials in n8n
4. Point the `Append or update row in sheet` node to your target sheet
5. Run the workflow