# Zapier Integration Guide: CRM Hygiene & Deduplication Engine

Run **CRM Hygiene & Deduplication Engine** (`trovevault/crm-hygiene-deduplication-engine`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Sales Ops & Revenue Intelligence
- **Actor Store Page:** https://apify.com/trovevault/crm-hygiene-deduplication-engine?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-hygiene-deduplication-engine

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~crm-hygiene-deduplication-engine/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
