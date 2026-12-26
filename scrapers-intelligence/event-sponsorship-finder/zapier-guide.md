# Zapier Integration Guide: Event Sponsorship Opportunity Finder

Run **Event Sponsorship Opportunity Finder** (`trovevault/event-sponsorship-finder`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Specialized Scrapers & Market Intelligence
- **Actor Store Page:** https://apify.com/trovevault/event-sponsorship-finder?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=event-sponsorship-finder

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~event-sponsorship-finder/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "cities": [
    "Lisbon"
  ],
  "sponsorProfile": "A B2B developer-tools company seeking AI founders, technical leaders, and senior engineers for product demos and partnerships.",
  "themes": [
    "AI",
    "startup founders",
    "developer tools"
  ],
  "maxResults": 5
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
