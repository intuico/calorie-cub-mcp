---
name: calorie-cub
description: Log meals, check calories and macros, edit custom foods, save recipes, and track weight in a person's Calorie Cub diary through its MCP server. Use when someone asks to log what they ate, see what they ate, check progress against calorie or protein goals, edit a saved food label, or save a recipe.
homepage: https://caloriecub.com/calorie-tracker-mcp-server
---

# Calorie Cub

Calorie Cub is a calorie and macro diary built for AI agents. One verified food catalog (USDA FoodData Central and published menus from more than 70 US restaurant chains), one private diary per person across web, iOS, and Android. There is no local daemon or package to install: everything runs over hosted Streamable HTTP MCP.

- Remote MCP server: `https://mcp.caloriecub.com/mcp` (Streamable HTTP, stateless)
- Auth: OAuth 2.1 with PKCE (S256) and dynamic client registration, or a personal API key (`Authorization: Bearer cc_...`)
- Auth & scopes guide: https://caloriecub.com/auth.md
- Full connector documentation (all 21 tools, limits, errors): https://caloriecub.com/calorie-tracker-mcp-server
- Custom foods REST API: https://caloriecub.com/custom-foods-api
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

For clients that do not support OAuth, the person can create a personal API key in Calorie Cub Settings → API and automation → Manage API access (`cc_...`) and configure it as `Authorization: Bearer cc_...`. Never paste a key or password into chat or commits.

## Log a meal

1. `search_foods` with what the person ate (include the restaurant name for chain items). Pick the closest match and one of its serving ids.
2. `log_meal` with `food_id`, `serving_id`, `quantity`, `meal` (breakfast, lunch, dinner, snacks), the person's local `date` (YYYY-MM-DD), and a fresh `idempotency_key`. Reuse a key only to retry the same request. The server computes nutrition; never send numbers.
3. If nothing matches, Pro users can use `save_food` with the label values (leave unknown nutrients null), then log it. Free users can create the food in Calorie Cub. Never claim an unmatched item was saved.
4. With Pro, use `save_recipe` for something they eat often. Anyone with logging access can log an existing recipe like a food.

## Edit a private food

For “Change my saved granola to 210 calories and 8 g of protein per serving,” use `search_foods` and `get_food` with `diary:read` to verify the private food, current version and basis. Ask if the food or units are unclear. Values are per default serving for `serving` or per 100 g for `g100`.

With Pro and `library:write`, call `update_food` with only the requested changes. Example arguments for a serving-based food at version 3, using the actual ID and version from `get_food` in place of the sample values.

```json
{"food_id":"your-food-id","version":3,"nutrition":{"calories":210,"protein_g":8}}
```

Omit unchanged values. Pass null only to clear a nullable field. On `version_conflict`, check the latest food and confirm before retrying. If editing is unavailable, offer the free app path **Library → My foods → select the food → Edit food → Save changes**.

Explain that only new logs use the new values. Previously logged meals, including today’s, diary totals and saved recipes stay unchanged. Use `update_meal` only for an entry’s quantity, meal or date.

To delete a saved food, direct the user to Library → My foods → select the food → Delete food in the app. `delete_meal` removes one diary entry only. Never clear the food’s fields or remove diary entries to simulate deleting a food.

## Free AI logging

With diary write permission, Free accounts can try `log_meal` for three separate 24-hour periods shared across assistants. Each period starts on the next successful meal save outside an active period. No card is needed. Relay `message_to_user` once when present, with the local deadline if known. Confirm only items that saved. If logging is blocked, offer free manual logging or https://caloriecub.com/pro. Never promise a subscription trial. Other writes require Pro.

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
- For `plan_limit`, `insufficient_scope` or `daily_limit_reached`, stop and explain the message. Retry only unsaved items after the person resolves the issue and asks. MCP tool calls and personal API requests share a daily limit of 200 on Free or 2,000 on Pro, resetting at 00:00 UTC.
- `send_feedback` is only for sending feedback to the Calorie Cub team after the person explicitly agrees (max 3/day).
- Calorie Cub is a food diary, not medical advice.
