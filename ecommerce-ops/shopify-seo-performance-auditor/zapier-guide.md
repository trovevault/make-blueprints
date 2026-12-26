# Zapier Integration Guide: Shopify SEO & Performance Auditor

Run **Shopify SEO & Performance Auditor** (`trovevault/shopify-seo-performance-auditor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/shopify-seo-performance-auditor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shopify-seo-performance-auditor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~shopify-seo-performance-auditor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "startUrls": [
    {
      "url": "https://www.deathwishcoffee.com",
      "label": "Public Shopify storefront"
    }
  ],
  "maxPagesPerStore": 5
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
