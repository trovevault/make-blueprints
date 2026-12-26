# Zapier Integration Guide: Pokémon Card Price Analyzer

Run **Pokémon Card Price Analyzer** (`trovevault/pokemon-card-price-analyzer`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/pokemon-card-price-analyzer?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=pokemon-card-price-analyzer

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~pokemon-card-price-analyzer/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "cards": [
    {
      "name": "Pikachu",
      "set": "Base Set",
      "number": "58/102",
      "variant": "Unlimited Normal",
      "candidatePrice": 25
    }
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
