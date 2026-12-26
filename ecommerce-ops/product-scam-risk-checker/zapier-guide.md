# Zapier Integration Guide: Product Scam Risk Checker

Run **Product Scam Risk Checker** (`trovevault/product-scam-risk-checker`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/product-scam-risk-checker?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=product-scam-risk-checker

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~product-scam-risk-checker/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "urls": [
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static",
      "label": "demo store homepage"
    },
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static/product/31",
      "label": "demo product page"
    }
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
