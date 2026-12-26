# Zapier Integration Guide: Hotel & Stay Price Comparison

Run **Hotel & Stay Price Comparison** (`trovevault/hotel-stay-price-comparison`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/hotel-stay-price-comparison?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=hotel-stay-price-comparison

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~hotel-stay-price-comparison/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "destination": "Lisbon, Portugal",
  "checkIn": "2026-09-12",
  "checkOut": "2026-09-15",
  "guests": 2,
  "rooms": 1,
  "accommodationTypes": [
    "hotel",
    "aparthotel",
    "guesthouse",
    "short_term_rental"
  ],
  "maxTotalPrice": 1000,
  "requiredAmenities": [],
  "preferredAmenities": [],
  "maxResults": 1
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
