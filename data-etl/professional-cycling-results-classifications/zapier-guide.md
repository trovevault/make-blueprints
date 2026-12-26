# Zapier Integration Guide: Professional Cycling Results & Classifications

Run **Professional Cycling Results & Classifications** (`trovevault/professional-cycling-results-classifications`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Data Validation & Stateless ETL
- **Actor Store Page:** https://apify.com/trovevault/professional-cycling-results-classifications?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=professional-cycling-results-classifications

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~professional-cycling-results-classifications/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "raceName": "Tour de France",
  "year": 2024,
  "resultScope": "winners_only",
  "maxRankPerClassification": 1,
  "includeStagePositions": false
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
