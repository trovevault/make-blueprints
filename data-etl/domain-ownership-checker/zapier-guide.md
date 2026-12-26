# Zapier Integration Guide: Domain Ownership Checker

Run **Domain Ownership Checker** (`trovevault/domain-ownership-checker`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Data Validation & Stateless ETL
- **Actor Store Page:** https://apify.com/trovevault/domain-ownership-checker?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=domain-ownership-checker

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~domain-ownership-checker/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "domains": [
    "apify.com",
    "cloudflare.com",
    "example.com"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
