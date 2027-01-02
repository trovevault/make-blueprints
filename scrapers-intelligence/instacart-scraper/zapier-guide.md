# Scrape Instacart grocery prices with Zapier

Run **Instacart Scraper** (`trovevault/instacart-scraper`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Actor Store Page:** https://apify.com/trovevault/instacart-scraper?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=instacart-scraper

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~instacart-scraper/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "searchTerms": [
    "milk"
  ],
  "maxResultsPerSearch": 20
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
