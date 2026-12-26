# Zapier Integration Guide: Email Domain Blacklist Checker

Run **Email Domain Blacklist Checker** (`trovevault/email-domain-blacklist-checker`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Data Validation & Stateless ETL
- **Actor Store Page:** https://apify.com/trovevault/email-domain-blacklist-checker?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-domain-blacklist-checker

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~email-domain-blacklist-checker/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "domains": [
    "mybrand.com",
    "newsletter.example.com"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
