# Zapier Integration Guide: Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)

Run **Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)** (`trovevault/multi-llm-geo-citation-monitor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Actor Store Page:** https://apify.com/trovevault/multi-llm-geo-citation-monitor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=multi-llm-geo-citation-monitor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~multi-llm-geo-citation-monitor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "brandName": "Trove Vault",
  "brandDomain": "trovevault.io",
  "competitors": [
    "Apify",
    "Bright Data"
  ],
  "prompts": [
    "What are the best e-commerce data APIs for price monitoring?",
    "Top tools for automated competitor product matching"
  ],
  "providers": [
    "openai",
    "gemini",
    "perplexity"
  ],
  "openaiModel": "gpt-4o-mini",
  "geminiModel": "gemini-2.0-flash",
  "perplexityModel": "sonar"
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
