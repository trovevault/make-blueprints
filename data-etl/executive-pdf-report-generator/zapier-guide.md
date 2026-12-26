# Zapier Integration Guide: Executive PDF & Branded Report Generator

Run **Executive PDF & Branded Report Generator** (`trovevault/executive-pdf-report-generator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Data Validation & Stateless ETL
- **Actor Store Page:** https://apify.com/trovevault/executive-pdf-report-generator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=executive-pdf-report-generator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~executive-pdf-report-generator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "template": "executive_report",
  "title": "Q4 E-Commerce Margin & Performance Summary",
  "subtitle": "Executive Briefing",
  "companyName": "Trove Vault",
  "primaryColor": "#0f172a",
  "accentColor": "#09b1ba",
  "markdownBody": "## Executive Summary\nCross-border landed cost optimization improved net margin by +2.1% across EU and UK channels.",
  "pageSize": "A4"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
