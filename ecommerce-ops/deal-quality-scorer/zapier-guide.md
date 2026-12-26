# Zapier Integration Guide: Product Price History & Deal Quality Scorer

Run **Product Price History & Deal Quality Scorer** (`trovevault/deal-quality-scorer`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/deal-quality-scorer?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=deal-quality-scorer

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~deal-quality-scorer/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "productUrls": [
    {
      "url": "https://www.brooklinen.com/products/pride-stripe-beach-towel-last-call"
    },
    {
      "url": "https://www.allbirds.com/products/mens-tree-runners"
    }
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
