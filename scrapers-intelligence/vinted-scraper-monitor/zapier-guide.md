# Zapier Integration Guide: Vinted Scraper & New Listing Monitor

Run **Vinted Scraper & New Listing Monitor** (`trovevault/vinted-scraper-monitor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Actor Store Page:** https://apify.com/trovevault/vinted-scraper-monitor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=vinted-scraper-monitor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~vinted-scraper-monitor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "mode": "scrape_current",
  "searchTerms": [
    "barbour jacket"
  ],
  "countries": [
    "fr"
  ],
  "maxResultsPerSearch": 20,
  "firstRunMode": "return_current"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
