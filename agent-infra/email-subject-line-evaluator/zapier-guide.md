# Zapier Integration Guide: Email Subject Line A/B Test Evaluator

Run **Email Subject Line A/B Test Evaluator** (`trovevault/email-subject-line-evaluator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Actor Store Page:** https://apify.com/trovevault/email-subject-line-evaluator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-subject-line-evaluator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~email-subject-line-evaluator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "subjectLines": [
    "Summer sale: 20% off until Sunday",
    "Something special just landed ☀️",
    "{{first_name}}, your summer offer is here"
  ],
  "campaignType": "promotion",
  "industry": "ecommerce",
  "audienceContext": "existing_customers",
  "campaignTopic": "20% off the summer collection until Sunday"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
