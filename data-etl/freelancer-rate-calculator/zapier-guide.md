# Zapier Integration Guide: Freelancer Rate Calculator - Hourly, Daily & Retainer

Run **Freelancer Rate Calculator - Hourly, Daily & Retainer** (`trovevault/freelancer-rate-calculator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Data Validation & Stateless ETL
- **Actor Store Page:** https://apify.com/trovevault/freelancer-rate-calculator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=freelancer-rate-calculator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~freelancer-rate-calculator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "desiredAnnualIncome": 60000,
  "countries": [
    "United States"
  ],
  "billingModels": [
    "Hourly",
    "Daily (8h)",
    "Weekly",
    "Monthly Retainer",
    "Project Minimum (5 days)"
  ],
  "currency": "USD",
  "weeklyWorkingHours": 40,
  "billableTimePercent": 65,
  "annualVacationDays": 20,
  "annualOverheadCosts": 5000,
  "desiredProfitMargin": 15
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
