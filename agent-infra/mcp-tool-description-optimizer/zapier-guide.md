# Zapier Integration Guide: MCP Tool Description Optimizer

Run **MCP Tool Description Optimizer** (`trovevault/mcp-tool-description-optimizer`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Actor Store Page:** https://apify.com/trovevault/mcp-tool-description-optimizer?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-tool-description-optimizer

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~mcp-tool-description-optimizer/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "toolsJson": "{\n  \"tools\": [\n    {\n      \"name\": \"search_documents\",\n      \"description\": \"Search docs\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\", \"description\": \"query\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"find_document\",\n      \"description\": \"Find a document\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"delete_document\",\n      \"description\": \"Delete a document by id\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"documentId\": { \"type\": \"string\" },\n          \"confirm\": { \"type\": \"boolean\", \"description\": \"confirm deletion\" }\n        },\n        \"required\": [\"documentId\", \"confirm\"]\n      }\n    }\n  ]\n}",
  "agentContext": "Knowledge-base agent with document search, retrieval, update, and deletion tools."
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
