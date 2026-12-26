# Check if an online store is ready for AI shopping agents with Zapier

Run **AI Commerce Agent Readiness Auditor** (`trovevault/ai-commerce-agent-readiness-auditor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** RegTech, Legal & EU Compliance
- **Actor Store Page:** https://apify.com/trovevault/ai-commerce-agent-readiness-auditor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-commerce-agent-readiness-auditor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~ai-commerce-agent-readiness-auditor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "startUrls": [
    {
      "url": "https://demo.saleor.io/",
      "label": "Saleor demo storefront"
    }
  ],
  "shoppingTasks": [
    "Find a product suitable as a gift",
    "Find shipping or delivery information"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
