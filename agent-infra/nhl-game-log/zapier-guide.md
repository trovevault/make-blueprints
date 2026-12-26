# Zapier Integration Guide: NHL Game Log: Player & Team Match History

Run **NHL Game Log: Player & Team Match History** (`trovevault/nhl-game-log`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Actor Store Page:** https://apify.com/trovevault/nhl-game-log?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=nhl-game-log

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~nhl-game-log/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "players": [
    "Connor McDavid"
  ],
  "maxItems": 10
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
