# Zapier Integration Guide: Marketplace Fee & Profit Calculator

Run **Marketplace Fee & Profit Calculator** (`trovevault/marketplace-fee-calculator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/marketplace-fee-calculator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=marketplace-fee-calculator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~marketplace-fee-calculator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "country": "US",
  "marketplaces": [
    "amazon",
    "ebay",
    "etsy"
  ],
  "fulfillmentScenario": "compare",
  "products": [
    {
      "sku": "ceramic-mug-12oz",
      "productName": "12 oz ceramic mug",
      "category": "home_kitchen",
      "salePrice": 24.99,
      "productCost": 6.25,
      "shippingCharged": 4.99,
      "shippingCostToSeller": 5.65,
      "weightOz": 14,
      "lengthIn": 5,
      "widthIn": 4,
      "heightIn": 4
    }
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
