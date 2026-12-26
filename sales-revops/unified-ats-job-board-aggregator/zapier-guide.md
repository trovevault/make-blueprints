# Collect jobs from Greenhouse, Lever, Ashby, and Workable with Zapier

Run **Unified ATS Job Board Aggregator** (`trovevault/unified-ats-job-board-aggregator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Sales Ops & Revenue Intelligence
- **Actor Store Page:** https://apify.com/trovevault/unified-ats-job-board-aggregator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=unified-ats-job-board-aggregator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~unified-ats-job-board-aggregator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "companySlugs": [
    "stripe",
    "openai"
  ],
  "atsPlatforms": [
    "auto"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
