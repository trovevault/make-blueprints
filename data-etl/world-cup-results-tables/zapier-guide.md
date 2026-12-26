# Zapier Integration Guide: World Cup Results & Tables

Run **World Cup Results & Tables** (`trovevault/world-cup-results-tables`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Data Validation & Stateless ETL
- **Actor Store Page:** https://apify.com/trovevault/world-cup-results-tables?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=world-cup-results-tables

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~world-cup-results-tables/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "year": "2026"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
