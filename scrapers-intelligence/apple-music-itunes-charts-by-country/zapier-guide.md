# Zapier Integration Guide: Apple Music & iTunes Top Charts by Country

Run **Apple Music & iTunes Top Charts by Country** (`trovevault/apple-music-itunes-charts-by-country`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Actor Store Page:** https://apify.com/trovevault/apple-music-itunes-charts-by-country?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=apple-music-itunes-charts-by-country

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~apple-music-itunes-charts-by-country/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "markets": [
    "United States"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
