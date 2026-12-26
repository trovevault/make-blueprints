# Zapier Integration Guide: Ryanair Fare Finder

Run **Ryanair Fare Finder** (`trovevault/ryanair-fare-finder`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/ryanair-fare-finder?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ryanair-fare-finder

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~ryanair-fare-finder/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "originCity": "Lisbon, Portugal",
  "destinationCity": "London, United Kingdom"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
