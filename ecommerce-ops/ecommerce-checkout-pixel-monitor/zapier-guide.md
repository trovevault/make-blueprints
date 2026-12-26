# Zapier Integration Guide: E-Commerce Checkout & Conversion Pixel Synthetic Monitor

Run **E-Commerce Checkout & Conversion Pixel Synthetic Monitor** (`trovevault/ecommerce-checkout-pixel-monitor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/ecommerce-checkout-pixel-monitor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-checkout-pixel-monitor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~ecommerce-checkout-pixel-monitor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "productUrls": [
    "https://www.allbirds.com/products/mens-wool-runners"
  ],
  "platform": "auto",
  "expectedPixels": [
    "meta",
    "ga4",
    "gtm"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
