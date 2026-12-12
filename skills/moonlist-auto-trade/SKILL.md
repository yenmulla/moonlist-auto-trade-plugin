---
name: moonlist-auto-trade
description: Manage 24/7 Base Mainnet spot trading rules, Vault balances, AI Auto-Pilot, and emergency kill-switch via the moonlist-auto-trade MCP server.
---

# Moonlist Auto-Trade Skill

Use the `moonlist-auto-trade` MCP tools to inspect and manage the user's live 24/7 Base Mainnet spot trading account.

## Available Tools
- `get_live_prices`: Fetch real-time USD spot prices for BTC, ETH, SOL, LINK, AAVE, AERO, and UNI.
- `get_account_state`: Fetch Vault USDC balance, spot token positions, active rules, recent trades, and AI Auto-Pilot configuration.
- `create_spot_rule`: Create a live 24/7 spot rule (`BUY_SELL_PAIR`, `SELL_BUY_PAIR`, `BUY_LIMIT`, `SELL_LIMIT`).
- `toggle_spot_rule`: Pause or resume an existing rule by `ruleId`.
- `delete_spot_rule`: Permanently delete a rule by `ruleId`.
- `configure_ai_pilot`: Enable/disable AI Auto-Pilot and update budget, risk profile (`conservative`, `balanced`, `active`), allowed coins, or LLM brain (`moonlist`, `claude`, `gemini`, `chatgpt`).
- `stop_or_resume_trading`: Trigger or clear the emergency kill switch.

## Safety Guidelines
1. **Always check state before creating a rule**: Call `get_account_state` (and `get_live_prices` if needed) first so you verify the user's live Vault USDC or token balance and current market price.
2. **Validate price order**: For `BUY_SELL_PAIR` and `SELL_BUY_PAIR`, `buyPrice` must be strictly lower than `sellPrice`.
3. **Confirm destructive or high-impact changes**: Before deleting rules, enabling live AI Auto-Pilot, or changing the kill switch, clearly summarize the parameters (`symbol`, `type`, `amountUsd`/`amountTokens`, `buyPrice`, `sellPrice`, `repeatLoop`) in plain English.
4. **Never expose raw tokens**: Do not echo the user's `ml_mcp_...` token or LLM API keys in responses.
