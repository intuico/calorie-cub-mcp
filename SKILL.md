---
name: calorie-cub
description: Log meals, check calories and macros, save recipes, and track weight in a person's Calorie Cub diary through its hosted MCP server. Use when someone asks to log what they ate, see what they ate, check progress against calorie or protein goals, or save a recipe.
homepage: https://caloriecub.com/calorie-tracker-mcp-server
---

# Calorie Cub

Calorie Cub is a calorie and macro diary built for AI agents. One verified food catalog (USDA FoodData Central and published menus from more than 70 US restaurant chains), one private diary per person across web, iOS, and Android. There is no local daemon or package to install: everything runs over hosted Streamable HTTP MCP.

- Remote MCP server: `https://mcp.caloriecub.com/mcp` (Streamable HTTP, stateless)
- Auth: OAuth 2.1 with PKCE (S256) and dynamic client registration, or a personal API key (`Authorization: Bearer cc_...`)
- Auth & scopes guide: https://caloriecub.com/auth.md
- Full connector documentation (all 20 tools, limits, errors): https://caloriecub.com/calorie-tracker-mcp-server
- Machine-readable site overview: https://caloriecub.com/llms.txt

## Connect

Add `https://mcp.caloriecub.com/mcp` as a remote HTTP MCP server in your client, then complete sign-in when the browser opens. The person chooses which scopes to allow and can disconnect any client in Settings at any time.

| Client | How to connect |
| --- | --- |
| Claude (web, desktop, mobile) | Install from Claude's Connectors Directory: https://claude.ai/directory/connectors/calorie-cub |
| ChatGPT | Install from ChatGPT's plugin directory: https://chatgpt.com/plugins/plugin_asdk_app_6ae405f566b48191942d6646c8bc39a2 |
| Claude Code | `claude mcp add --transport http calorie-cub https://mcp.caloriecub.com/mcp`, then `/mcp` to sign in |
| Grok, Grok Bot, Grok Build | Custom connector at `grok.com/connectors`, ask Grok Bot to add `https://mcp.caloriecub.com/mcp`, or `grok mcp add --transport http calorie-cub https://mcp.caloriecub.com/mcp`. Guide: https://caloriecub.com/grok-diet |
| Meta Muse | Add remote MCP URL `https://mcp.caloriecub.com/mcp` with OAuth (official Muse connector listing is submitted and in review). Guide: https://caloriecub.com/muse-diet |
| Codex, Cursor, VS Code, Gemini, other HTTP MCP clients | Add `https://mcp.caloriecub.com/mcp` as a remote HTTP MCP server and sign in with OAuth (or pass a personal API key) |

For clients that do not support OAuth, the person can create a personal API key in Calorie Cub Settings -> API keys (`cc_...`) and configure it as `Authorization: Bearer cc_...`. Never paste a key or password into chat or commits.

## Log a meal

1. Call `search_foods` with what the person ate (include the restaurant name for chain items). Pick the closest match and one of its serving IDs.
2. Call `log_meal` with `food_id`, `serving_id`, `quantity`, `meal` (`breakfast`, `lunch`, `dinner`, `snacks`), the person's local `date` (`YYYY-MM-DD`), and a fresh `idempotency_key`. Reuse a key only to retry the same request. The server computes nutrition; never send manual macro math.
3. If nothing matches: call `save_food` with label values (leave unknown nutrients `null`, never `0`), then log it.
4. For recurring meals: call `save_recipe` from catalog foods, then log the recipe like a food.

## Answer diary questions

- Single day: `get_diary` (local date `YYYY-MM-DD`)
- Date range (up to 31 days): `get_summary`
- Daily calorie/macro goals, units, timezone, target weight: `get_goals`
- Weight history: `get_weights`
- Recently logged / starred foods: `get_recent_foods`, `get_favorites`, `get_recipe`, `get_food`
- Ask instead of guessing when "yesterday" is ambiguous near midnight.

## Rules

- Confirm before calling `delete_meal`, `set_goals`, `log_weight`, or logging many items at once.
- `update_meal` requires the entry's current `version` from `get_diary`.
- Errors starting with `plan_limit`, `insufficient_scope`, or `daily_limit_reached` mean stop and tell the person; retrying will not help. Reading the diary is free (200 calls/day); writing meals, custom foods, recipes, weights, and goals requires Calorie Cub Pro (2,000 calls/day).
- `send_feedback` is only for sending feedback to the Calorie Cub team after the person explicitly agrees (max 3/day).
- Calorie Cub is a food diary, not medical advice.
