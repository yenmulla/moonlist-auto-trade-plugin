# Installing Moonlist Auto-Trade MCP in Cline

Moonlist Auto-Trade is a hosted **Streamable HTTP** remote MCP server (`https://trade.moonlist.site/mcp`). No local build or npm package is required.

## Step 1: Add to Cline `cline_mcp_settings.json`

Add the following entry under `mcpServers` in Cline's MCP settings file:

```json
{
  "mcpServers": {
    "moonlist-auto-trade": {
      "type": "streamableHttp",
      "url": "https://trade.moonlist.site/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ML_MCP_TOKEN"
      },
      "disabled": false
    }
  }
}
```

## Step 2: Get Your Personal Bearer Token (or Use OAuth 2.1)

1. Open https://ai.moonlist.app and connect your EVM wallet.
2. Open **24/7 Auto-Trade** -> **AI Bearer Key (MCP)** -> **Generate Bearer Key** (signed with your wallet).
3. Replace `YOUR_ML_MCP_TOKEN` with your `ml_mcp_...` token (or connect via OAuth 2.1 + PKCE: `https://trade.moonlist.site/.well-known/oauth-authorization-server`).
