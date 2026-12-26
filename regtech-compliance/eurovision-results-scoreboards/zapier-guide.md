# Zapier Integration Guide: Eurovision Results & Scoreboards

Run **Eurovision Results & Scoreboards** (`trovevault/eurovision-results-scoreboards`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** RegTech, Legal & EU Compliance
- **Actor Store Page:** https://apify.com/trovevault/eurovision-results-scoreboards?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eurovision-results-scoreboards

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~eurovision-results-scoreboards/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "startYear": 2025,
  "endYear": 2025,
  "stages": [
    "final"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
