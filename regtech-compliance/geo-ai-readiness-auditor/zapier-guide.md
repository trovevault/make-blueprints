# Zapier Integration Guide: GEO & AI-Readiness Auditor

Run **GEO & AI-Readiness Auditor** (`trovevault/geo-ai-readiness-auditor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** RegTech, Legal & EU Compliance
- **Actor Store Page:** https://apify.com/trovevault/geo-ai-readiness-auditor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=geo-ai-readiness-auditor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~geo-ai-readiness-auditor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "domains": [
    "apify.com",
    "stripe.com"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
