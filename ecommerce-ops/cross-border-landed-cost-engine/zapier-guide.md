# Zapier Integration Guide: Cross-Border Landed Cost & Marketplace Margin Engine

Run **Cross-Border Landed Cost & Marketplace Margin Engine** (`trovevault/cross-border-landed-cost-engine`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/cross-border-landed-cost-engine?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cross-border-landed-cost-engine

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~cross-border-landed-cost-engine/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "sku": "SKU-DEMO-01",
  "unitCost": 14.5,
  "costCurrency": "USD",
  "shippingCost": 4.2,
  "sellingPrice": 49.99,
  "sellingCurrency": "EUR",
  "originCountry": "CN",
  "destinationCountry": "DE",
  "category": "apparel",
  "marketplace": "amazon_fba_eu",
  "weightKg": 0.45,
  "returnRatePct": 8,
  "targetMarginPct": 25
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
