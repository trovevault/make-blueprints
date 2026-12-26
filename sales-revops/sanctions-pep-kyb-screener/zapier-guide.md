# Zapier Integration Guide: Sanctions, PEP & Adverse-Registry KYB Screener

Run **Sanctions, PEP & Adverse-Registry KYB Screener** (`trovevault/sanctions-pep-kyb-screener`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Sales Ops & Revenue Intelligence
- **Actor Store Page:** https://apify.com/trovevault/sanctions-pep-kyb-screener?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sanctions-pep-kyb-screener

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~sanctions-pep-kyb-screener/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "names": [
    "Acme Robotics Inc",
    "Bank Melli Iran"
  ],
  "lists": [
    "ofac_sdn",
    "ofac_consolidated"
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
