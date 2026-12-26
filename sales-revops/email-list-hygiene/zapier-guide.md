# Zapier Integration Guide: Email List Hygiene

Run **Email List Hygiene** (`trovevault/email-list-hygiene`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Sales Ops & Revenue Intelligence
- **Actor Store Page:** https://apify.com/trovevault/email-list-hygiene?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-list-hygiene

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~email-list-hygiene/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "emails": [
    "valid@gmail.com",
    "admin@example.com",
    "user@mailinator.com",
    "test@nonexistentdomain12345.com"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
