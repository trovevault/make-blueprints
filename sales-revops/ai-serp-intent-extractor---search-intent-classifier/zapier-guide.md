# Zapier Integration Guide: SERP Intent Extractor - Search Intent Classifier

Run **SERP Intent Extractor - Search Intent Classifier** (`trovevault/ai-serp-intent-extractor---search-intent-classifier`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Sales Ops & Revenue Intelligence
- **Actor Store Page:** https://apify.com/trovevault/ai-serp-intent-extractor---search-intent-classifier?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-serp-intent-extractor---search-intent-classifier

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~ai-serp-intent-extractor---search-intent-classifier/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "keywords": [
    "best robot vacuum cleaner",
    "how to clean carpet",
    "buy dyson v15",
    "coffee shops near me"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
