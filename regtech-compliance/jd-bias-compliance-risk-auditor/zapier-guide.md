# Zapier Integration Guide: Job Description Bias And Risk Auditor

Run **Job Description Bias And Risk Auditor** (`trovevault/jd-bias-compliance-risk-auditor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** RegTech, Legal & EU Compliance
- **Actor Store Page:** https://apify.com/trovevault/jd-bias-compliance-risk-auditor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=jd-bias-compliance-risk-auditor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~jd-bias-compliance-risk-auditor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "jobDescription": "Senior Growth Rockstar\n\nWe are looking for a young and energetic digital native to join our fast-paced team in London. The ideal candidate is a native English speaker who can work long hours under pressure, travel at short notice, and thrive in a work-hard-play-hard culture. Must have 10+ years of SaaS experience and be able to lift office equipment when needed. Competitive salary. Remote friendly."
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
