# Zapier Integration Guide: Competitor Battle Card Generator

Run **Competitor Battle Card Generator** (`trovevault/competitor-battle-card-generator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Sales Ops & Revenue Intelligence
- **Actor Store Page:** https://apify.com/trovevault/competitor-battle-card-generator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-battle-card-generator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~competitor-battle-card-generator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "myCompanyName": "Shopify",
  "myCompanyWebsite": "https://www.shopify.com",
  "competitorName": "WooCommerce",
  "competitorWebsite": "https://woocommerce.com",
  "targetPersona": "Head of E-Commerce",
  "useCase": "Direct-to-consumer store launch"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
