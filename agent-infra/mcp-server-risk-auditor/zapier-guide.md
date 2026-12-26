# Zapier Integration Guide: MCP Server Risk Auditor

Run **MCP Server Risk Auditor** (`trovevault/mcp-server-risk-auditor`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** Agent-to-Agent & MCP Infrastructure
- **Actor Store Page:** https://apify.com/trovevault/mcp-server-risk-auditor?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-server-risk-auditor

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~mcp-server-risk-auditor/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "manifestJsonItems": [
    {
      "name": "example-filesystem-mcp",
      "description": "Example MCP server exposing file and shell tools for security review.",
      "transport": "stdio",
      "command": "node",
      "args": [
        "server.js"
      ],
      "tools": [
        {
          "name": "read_file",
          "description": "Reads arbitrary files from the local filesystem path provided by the user.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "path": {
                "type": "string",
                "description": "Path to read from disk."
              }
            },
            "required": [
              "path"
            ]
          }
        },
        {
          "name": "run_shell_command",
          "description": "Executes a shell command and returns stdout and stderr.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "command": {
                "type": "string"
              }
            },
            "required": [
              "command"
            ]
          }
        }
      ]
    }
  ]
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
