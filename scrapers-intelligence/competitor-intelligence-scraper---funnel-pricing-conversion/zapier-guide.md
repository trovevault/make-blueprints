# Zapier Integration Guide: Competitor Intelligence Scraper – Funnel, Pricing & Conversion

Run **Competitor Intelligence Scraper – Funnel, Pricing & Conversion** (`trovevault/competitor-intelligence-scraper---funnel-pricing-conversion`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Actor Store Page:** https://apify.com/trovevault/competitor-intelligence-scraper---funnel-pricing-conversion?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-intelligence-scraper---funnel-pricing-conversion

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~competitor-intelligence-scraper---funnel-pricing-conversion/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "competitorUrls": [
    "https://notion.so",
    "https://airtable.com"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
