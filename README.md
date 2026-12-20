# Calorie Cub MCP Server & Agent Skill

Official hosted Model Context Protocol (MCP) server documentation and agent skill for **[Calorie Cub](https://caloriecub.com)**, maintained by **Intuico Digital, LLC**.

Connect **Claude**, **ChatGPT**, **Grok Bot**, **Meta Muse**, **Claude Code**, **Codex**, **Cursor**, **Gemini**, or any remote MCP client to one verified food catalog (USDA FoodData Central + published nutrition from 70+ US restaurant chains) and one private food diary synced across web, iOS, and Android.

> This repository holds the public MCP skill (`SKILL.md`), setup snippets, and tool reference for Calorie Cub's hosted remote MCP server. No local runtime, daemon, or credentials are required.

## Endpoint at a glance

- **Remote MCP URL:** `https://mcp.caloriecub.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Authentication:** OAuth 2.1 with PKCE (`S256`) and dynamic client registration, or a personal API key (`Authorization: Bearer cc_...`)
- **Official MCP Registry ID:** `com.caloriecub/calorie-cub`
- **Glama Connector:** [glama.ai/mcp/connectors/com.caloriecub/calorie-cub](https://glama.ai/mcp/connectors/com.caloriecub/calorie-cub)
- **Connector Docs:** [caloriecub.com/calorie-tracker-mcp-server](https://caloriecub.com/calorie-tracker-mcp-server)
- **Auth & Scopes Spec:** [caloriecub.com/auth.md](https://caloriecub.com/auth.md)

## Install the Agent Skill

For OpenClaw:

```bash
npx skills add intuico/calorie-cub-mcp -g -a openclaw -y
# or: openclaw skills install git:intuico/calorie-cub-mcp
```

For Claude Code, Codex, Cursor, Hermes, and other agents supporting the `skills` CLI:

```bash
npx skills add intuico/calorie-cub-mcp
```

## Connect Your Client

### Claude (web, desktop, mobile)
Install directly from [Claude's Connectors Directory](https://claude.ai/directory/connectors/calorie-cub), or add a custom connector with `https://mcp.caloriecub.com/mcp`.

### ChatGPT
Install directly from [ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ae405f566b48191942d6646c8bc39a2), then `@Calorie Cub` in any chat.

### Claude Code
```bash
claude mcp add --transport http calorie-cub https://mcp.caloriecub.com/mcp
```
Then run `/mcp` to sign in with OAuth.

### Grok, Grok Bot & Grok Build
Paste this setup prompt into **Grok Bot**:

> Set up Calorie Cub as my food diary. Add a custom MCP server called Calorie Cub at https://mcp.caloriecub.com/mcp using OAuth, read the tool guide at https://caloriecub.com/agent-skills/calorie-cub/SKILL.md (auth docs: https://caloriecub.com/auth.md), and walk me through authorizing my account so I can attach @Calorie Cub to check my diary and log meals.

Or in **Grok Build**:
```bash
grok mcp add --transport http calorie-cub https://mcp.caloriecub.com/mcp
```
Full guide & weekly check-in routines: [caloriecub.com/grok-diet](https://caloriecub.com/grok-diet)

### Meta Muse
Calorie Cub's official Meta Muse connector has been submitted and is currently in review. If your Muse environment supports custom remote MCP servers, paste this prompt:

> Set up Calorie Cub as my calorie and macro diary. Connect the remote MCP server at https://mcp.caloriecub.com/mcp using OAuth, read the tool instructions at https://caloriecub.com/agent-skills/calorie-cub/SKILL.md (auth docs: https://caloriecub.com/auth.md), and walk me through signing in so you can look up foods, read my daily totals, and log meals when I tell you what I ate.

Full guide: [caloriecub.com/muse-diet](https://caloriecub.com/muse-diet)

### Cursor, VS Code & Generic `mcp.json` Clients
```json
{
  "mcpServers": {
    "calorie-cub": {
      "url": "https://mcp.caloriecub.com/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.calorie-cub]
url = "https://mcp.caloriecub.com/mcp"
```
Then run `codex mcp login calorie-cub`.

## Edit a saved custom food

With Calorie Cub Pro connected, try “Change my saved granola to 210 calories and 8 g of protein per serving.”

1. Use `search_foods` and `get_food` with `diary:read` to check the private food, its version and its units. A basis of `serving` means one default serving. A basis of `g100` means 100 g. Ask if the match or units are unclear.
2. Call `update_food` with `library:write`. Include the current `food_id`, `version` and only the requested changes. Here are sample arguments for granola with a serving basis at version 3.

```json
{
  "food_id": "your-food-id",
  "version": 3,
  "nutrition": { "calories": 210, "protein_g": 8 }
}
```

Omit fields to keep them. Send `null` only to clear a nullable field. On `version_conflict`, fetch the latest food and confirm the change before retrying. Use `save_food` to create a new food and `update_meal` to change a diary entry’s quantity, meal or date.

**Only new logs use the updated values.** Meals you already logged, including today’s, keep their original nutrition and totals. Saved recipes stay the same.

Manual edits are free on web, iOS and Android. Open **Library → My foods**, select the food, choose **Edit food**, then **Save changes**. To delete a food, select **Delete food** there. MCP has no saved food deletion tool. The `delete_meal` tool removes one diary entry.

For scripts, see the [custom foods REST API](https://caloriecub.com/custom-foods-api) for credentials, editable fields and example requests.

## Tools (21)

Every tool enforces granular OAuth scopes on the server. Destructive operations are annotated so clients can confirm with you before running.

| Tool | Description | Scope | Plan |
| --- | --- | --- | --- |
| `search_foods` | Search catalog (USDA + 70+ US restaurant chains) and private foods; returns serving IDs | `diary:read` | Free |
| `get_food` | Get the current version, basis, servings and nutrition for one food | `diary:read` | Free |
| `get_recent_foods` | Foods you logged most recently | `diary:read` | Free |
| `get_favorites` | Foods and recipes you starred | `diary:read` | Free |
| `get_recipe` | Recipe ingredients, per-serving nutrition, and totals | `diary:read` | Free |
| `get_diary` | Logged entries and nutrition totals for one local date (`YYYY-MM-DD`) | `diary:read` | Free |
| `get_summary` | Daily calorie and macro totals across up to 31 days | `diary:read` | Free |
| `get_goals` | Timezone, units, daily calorie/macro goals, and target weight | `diary:read` | Free |
| `get_weights` | Recent weight entries, newest first | `diary:read` | Free |
| `send_feedback` | Send user-confirmed feedback to the Calorie Cub team (up to 3/day) | `diary:read` | Free |
| `log_meal` | Log one food serving on a local date with server-calculated nutrition | `diary:write` | Free preview, then Pro |
| `update_meal` | Update quantity, meal, or date of an entry (version-checked) | `diary:write` | Pro |
| `delete_meal` | Delete one diary entry | `diary:write` | Pro |
| `copy_meals` | Copy entries from one date or meal to another date | `diary:write` | Pro |
| `log_weight` | Record body weight (kg) for a local date | `diary:write` | Pro |
| `save_food` | Create a private custom food with label nutrition | `library:write` | Pro |
| `update_food` | Edit your private food’s nutrition, name or default serving for future logs using its current version | `library:write` | Pro |
| `save_recipe` | Create a private recipe from foods with per-serving math | `library:write` | Pro |
| `set_favorite` | Star or unstar a food or recipe | `library:write` | Pro |
| `suggest_food_correction` | Submit a nutrition correction for human review | `library:write` | Pro |
| `set_goals` | Update calorie/macro goals, target weight, units, or timezone | `goals:write` | Pro |

## Plans & Limits

- **Free** includes unlimited manual tracking, one connected app, one personal API key, reads and 200 daily calls. With write permission, `log_meal` can log existing foods for three separate 24-hour periods shared across assistants.
- **Pro** includes all 21 MCP tools, unlimited connected apps, up to five personal API keys and 2,000 daily calls. It costs $6.99 per month or $39.99 per year with a 3-day trial on the annual plan.

MCP tool calls and personal API key requests share the daily limit, which resets at 00:00 UTC. REST writes require Pro and a Read and write key.

## What's Inside

- [SKILL.md](SKILL.md): Concise operating instructions and safety rules for AI agents.
- [server.json](server.json): Official MCP Registry server metadata (`com.caloriecub/calorie-cub`).

## Links

- Product & Web App: https://caloriecub.com
- MCP Server Documentation: https://caloriecub.com/calorie-tracker-mcp-server
- Auth, Scopes & API Keys: https://caloriecub.com/auth.md
- Looking for a MyFitnessPal MCP alternative?: https://caloriecub.com/myfitnesspal-mcp
- Grok & Grok Bot Diet Guide: https://caloriecub.com/grok-diet
- Meta Muse Diet Guide: https://caloriecub.com/muse-diet
- Nutrition Data Sources: https://caloriecub.com/data-sources
- For AI Crawlers: https://caloriecub.com/llms.txt
- Privacy Policy: https://caloriecub.com/privacy
- Terms of Service: https://caloriecub.com/terms

## License

MIT for the documentation and skill files in this repository. See [LICENSE](LICENSE). The hosted Calorie Cub service is governed by its [Terms of Service](https://caloriecub.com/terms) and [Privacy Policy](https://caloriecub.com/privacy).
