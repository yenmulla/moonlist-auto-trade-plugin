# Moonlist Auto-Trade Plugin

Open Plugin packaging the **Moonlist Auto-Trade Remote MCP Server** and agent skill for **24/7 non-custodial Base Mainnet spot automated trading** and **AI Auto-Pilot**.

- **Remote MCP Endpoint:** `https://trade.moonlist.site/mcp` (Streamable HTTP, OAuth 2.1 + PKCE)
- **Web App:** https://ai.moonlist.app
- **Docs:** https://moonlist.app/docs.html
- **Official MCP Registry:** `io.github.yenmulla/moonlist-auto-trade`
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.yenmulla/moonlist-auto-trade
- **Verified Base Vault:** [`0x478b0eD29b2fa45ab07174604DDc4B6345C36bdE`](https://basescan.org/address/0x478b0eD29b2fa45ab07174604DDc4B6345C36bdE)

## Included Tools
1. `get_live_prices` — Real-time USD spot prices for BTC, ETH, SOL, LINK, AAVE, AERO, and UNI.
2. `get_account_state` — Vault USDC balance, spot token positions, active rules, recent trades, and AI Auto-Pilot config.
3. `create_spot_rule` — Create a live 24/7 spot rule (`BUY_SELL_PAIR`, `SELL_BUY_PAIR`, `BUY_LIMIT`, `SELL_LIMIT`).
4. `toggle_spot_rule` — Pause or resume an existing rule.
5. `delete_spot_rule` — Permanently delete a rule.
6. `configure_ai_pilot` — Enable/disable AI Auto-Pilot, budget, risk profile, and allowed coins.
7. `stop_or_resume_trading` — Trigger or clear the emergency kill switch.

## Install in Cline / Cursor / Claude
See [`llms-install.md`](./llms-install.md) or add directly to your MCP config:

```json
{
  "mcpServers": {
    "moonlist-auto-trade": {
      "type": "streamableHttp",
      "url": "https://trade.moonlist.site/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ML_MCP_TOKEN"
      }
    }
  }
}
```
