<p align="center"><img src="assets/logo-400.png" width="96" alt="AutoPrintFarm"></p>

# AutoPrintFarm MCP server

Run a 3D print farm from Claude, ChatGPT, Cursor or any MCP client: live status of
Bambu Lab, Prusa and Klipper printers, the print queue, finished-goods stock, Etsy and
Shopify orders, the team worklist and analytics. Assistants can queue work and start
prints, and a print only starts on a bed a person has marked cleared, after you approve a
preview.

| | |
| --- | --- |
| Farm server (OAuth, no key to copy) | `https://api.autoprintfarm.com/mcp` |
| Guide server (no sign-in: docs, printer support, pricing) | `https://api.autoprintfarm.com/mcp/guide` |
| Setup guide | https://docs.autoprintfarm.com/connect-ai |

## Install

**Claude** (web, desktop, mobile): Customize → Connectors → Add custom connector →
`https://api.autoprintfarm.com/mcp`.

**Claude Code**

```bash
claude mcp add --transport http autoprintfarm https://api.autoprintfarm.com/mcp
# or the plugin, which adds the run-print-farm skill too:
/plugin marketplace add AutoPrintFarm/autoprintfarm-mcp
/plugin install autoprintfarm@autoprintfarm
```

**Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=autoprintfarm&config=eyJ1cmwiOiJodHRwczovL2FwaS5hdXRvcHJpbnRmYXJtLmNvbS9tY3AifQ==)

**VS Code**: [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=autoprintfarm&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.autoprintfarm.com%2Fmcp%22%7D)

**ChatGPT**: Settings → Connectors → Advanced → Developer mode, then Create with the
farm server URL.

**Gemini CLI**: `gemini extensions install https://github.com/AutoPrintFarm/autoprintfarm-mcp`

**Codex CLI** (`~/.codex/config.toml`):

```toml
[mcp_servers.autoprintfarm]
url = "https://api.autoprintfarm.com/mcp"
```

**Goose**: `goose configure` → Add Extension → Remote Extension (Streamable HTTP) → the farm
server URL.

**Kiro, Windsurf, Cline and other clients** (`mcp.json`):

```json
{ "mcpServers": { "autoprintfarm": { "url": "https://api.autoprintfarm.com/mcp" } } }
```

Sign in with your AutoPrintFarm account, pick the farm and what the assistant may do.
Only a farm's owners and admins can connect an AI app.

## Access levels

| Level | What the assistant can do | Plan |
| --- | --- | --- |
| View only | Read printers, live telemetry, jobs, files, stock, products, orders, worklist, wiki, analytics. | Free and Pro |
| Manage records | Also queue and update print jobs, cancel jobs that haven't started, create and cancel orders, create and assign worklist tasks, adjust stock, put a printer in maintenance, draft wiki pages. | Pro |
| Run prints | Also start, pause, resume and stop prints and switch printer lights. | Pro |

Change it anytime in AutoPrintFarm under Settings → API/MCP → Connected AI Apps.

## Safety

- A print starts only on a bed a person marked cleared. No assistant can mark a bed
  cleared.
- Start, resume and stop are two-step: a preview with every check, then your approval.
  If the printer, bed or job changes in between, the approval no longer counts.
- Failed checks are never overridden.
- No tool sends G-code or macros, changes temperatures, moves filament or the print
  head, or runs the bed sweeper.
- Control actions are rate-limited and every assistant action is logged.
- Text from customers and staff is fenced as untrusted data.

## Tools

Read: `account_overview`, `farm_overview`, `printers_list`, `printers_get`, `hubs_list`,
`hubs_get`, `hubs_discover_results`, `jobs_list`, `jobs_get`, `files_list`, `files_get`,
`inventory_list`, `inventory_alerts`, `inventory_get`, `materials_filament`,
`products_list`, `products_get`, `skus_list`, `skus_get`, `skus_bom`, `orders_list`,
`orders_get`, `worklist_list`, `worklist_get`, `wiki_search`, `wiki_get`, `team_list`,
`analytics_report`, `search_docs`, `check_printer_support`, `get_pricing`,
`send_feedback`.

Manage records: `jobs_create`, `jobs_update`, `jobs_cancel`, `jobs_retry`,
`orders_create`, `orders_cancel`, `orders_produce`, `worklist_create`,
`worklist_update`, `worklist_assign`, `inventory_adjust`, `inventory_set_threshold`,
`printers_start_maintenance`, `wiki_create`, `wiki_update`.

Run prints: `jobs_start`, `jobs_pause`, `jobs_resume`, `jobs_stop`, `printers_set_light`.

In Claude, ChatGPT and VS Code, `printers_list` also shows a live printer board (an MCP App).
It is display-only.

Prompts: Farm briefing, Why isn't this job printing?, Restock plan, Failure review,
Order backlog.

## Example prompts

- "What needs my attention on the farm right now?"
- "Why hasn't the job for order #1042 started?"
- "Which products should I print next to cover low stock and open orders?"
- "Queue 12 of the small planter on any free P1S."
- "Start the next queued job on X1C-2."

## Pricing

Viewing works on every plan. Managing records and running prints need Pro: $19/month with
3 printers, then $6 each for printers 4–5, $4 for 6–10 and $3 from 11; 7-day free trial.
https://autoprintfarm.com/pricing

## Feedback

Assistants can report problems and missing features with `send_feedback`. People can
open an issue here or email nate@autoprintfarm.com.

## Links

[Website](https://autoprintfarm.com) · [Docs](https://docs.autoprintfarm.com) ·
[Privacy](https://autoprintfarm.com/privacy) · [Terms](https://autoprintfarm.com/terms)

## License

The files in this repository are MIT licensed. AutoPrintFarm itself is a hosted service.
