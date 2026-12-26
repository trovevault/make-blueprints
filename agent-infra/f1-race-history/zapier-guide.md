# Zapier Integration Guide: Formula 1 Race History: Driver & Team Results

Run **Formula 1 Race History: Driver & Team Results** (`trovevault/f1-race-history`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Actor Store Page:** https://apify.com/trovevault/f1-race-history?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=f1-race-history

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~f1-race-history/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "drivers": [
    "Max Verstappen"
  ],
  "maxItems": 10
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
