# nepaltrekking.ai MCP Server & AI Connectors

[![MCP Endpoint Health](https://github.com/wearelastdoor/nepaltrekking-mcp/actions/workflows/mcp-health.yml/badge.svg)](https://github.com/wearelastdoor/nepaltrekking-mcp/actions/workflows/mcp-health.yml)

Public, free, strictly read-only **Model Context Protocol (MCP)** remote server and multi-platform AI connector kit for [nepaltrekking.ai](https://nepaltrekking.ai/), built and maintained by [LastDoor](https://lastdoorsolutions.com/).

Connect Claude, ChatGPT, Cursor, VS Code, Antigravity, or Gemini directly to verified Nepal trekking costs (13% Nepal VAT disclosed), 46 treks, 116 all-Nepal experiences across all 7 provinces, 24 mechanically ranked hotels, 2,432 TAAN and NMA registered Nepali agencies, deterministic altitude/permit/monsoon safety rules, and a 6-file local `nepal-trip/` folder builder.

## Live endpoints (no API key or login required)

| Endpoint | Purpose |
|---|---|
| `https://nepaltrekking.ai/mcp` | Remote MCP Streamable HTTP server (primary) |
| `https://nepaltrekking.ai/wp-json/nt/v1/mcp` | Remote MCP Streamable HTTP fallback |
| `https://nepaltrekking.ai/mcp/server-card` | Official MCP Server Card JSON (also `/.well-known/mcp/server-card.json`) |
| `https://nepaltrekking.ai/.well-known/ai-catalog.json` | Domain AI Discovery Catalog |
| `https://nepaltrekking.ai/openapi-gpt.json` | Read-only OpenAPI 3.1.0 Actions spec (ChatGPT Custom GPTs & Gemini) |
| `https://nepaltrekking.ai/skills/nepal-trip-planner/SKILL.md` | Public Agent Skill (`nepal-trip-planner`) |
| `https://nepaltrekking.ai/mcp-connect/` | Human setup guide with 1-click install buttons |
| `https://nepaltrekking.ai/llms.txt` | Plain-text Markdown catalog |

## Connect in 30 seconds

### Claude Code (CLI)

```bash
claude mcp add --transport http nepaltrekking https://nepaltrekking.ai/mcp
```

### Claude Desktop, Cursor, VS Code, or Antigravity (JSON)

```json
{
  "mcpServers": {
    "nepaltrekking": {
      "type": "http",
      "url": "https://nepaltrekking.ai/mcp"
    }
  }
}
```

One-click Cursor and VS Code deep links are available at [nepaltrekking.ai/mcp-connect](https://nepaltrekking.ai/mcp-connect/).

### ChatGPT (Connectors or Custom GPT Actions)

- **ChatGPT MCP Connector:** Add remote HTTPS URL `https://nepaltrekking.ai/mcp` (authentication: none).
- **ChatGPT Custom GPT Actions:** Click **Import from URL** and paste `https://nepaltrekking.ai/openapi-gpt.json` (see [chatgpt/instructions.md](chatgpt/instructions.md)).

### Google Gemini Gems

See [gemini/instructions.md](gemini/instructions.md) to ground a Gem in `https://nepaltrekking.ai/llms.txt` and `.md` route dossiers.

### Agent Skill (`skills/nepal-trip-planner/SKILL.md`)

Install [skills/nepal-trip-planner/SKILL.md](skills/nepal-trip-planner/SKILL.md) (or fetch `https://nepaltrekking.ai/skills/nepal-trip-planner/SKILL.md`) to guide any coding or desktop agent through researching a Nepal trip and creating a private local `nepal-trip/` folder.

## Available MCP tools (9 read-only tools)

| Tool | What it returns |
|---|---|
| `search_nepal_trips` | Filter all 46 treks and 116 experiences by keyword, region, Nepal province, category, season, days, altitude, budget, or crowd tier |
| `get_trek_dossier` | Full trek ledger (13% VAT), daily sleep-elevation itinerary, side trips, deterministic safety verdict, official permits, and source URLs |
| `get_experience_dossier` | Full experience details across 12 categories (peaks, safaris, day tours, road tours, pilgrimage, luxury, wellness, rivers, homestays) with deterministic safety rules |
| `calculate_trek_cost_split` | Deterministic solo vs small-group (1 to 12 trekkers) local cost split (pre-VAT and incl. 13% VAT) |
| `check_permits_and_safety` | Hard-coded altitude (>3,500 m), April 2023 guide, 22 March 2026 solo RAP, and monsoon rules, 7-clause insurance checklist, and Nepal emergency numbers |
| `search_verified_agencies` | Search all 2,432 TAAN and NMA registered agencies by name or tier (`verified`, `dual`, `flagged`) with cited Scam Watch notices (zero PII) |
| `search_hotels_and_lodges` | Search 24 mechanically ranked Nepal hotels and wellness sanctuaries with 100-point public-record scores, 13% VAT, and 2% Luxury Tax |
| `search_journal_and_know_nepal` | Search live published Nepal Journal field guides, route comparisons, and on-arrival visa tiers |
| `generate_trip_folder_kit` | Generates a 6-file local `nepal-trip/` Markdown blueprint (`README.md`, `itinerary-and-altitude.md`, `budget-and-permits.md`, `packing-and-gear.md`, `safety-and-emergency.md`, `agency-quote-checklist.md`) |

## Resources & guided prompts

- **Static Markdown resources:** `nepaltrekking://index`, `nepaltrekking://permits-and-safety`, `nepaltrekking://when-to-go`, `nepaltrekking://packing-list`, `nepaltrekking://journal`, `nepaltrekking://hotels`
- **URI templates:** `nepaltrekking://treks/{slug}`, `nepaltrekking://experiences/{slug}`, `nepaltrekking://journal/{slug}`, `nepaltrekking://hotels/{slug}`, `nepaltrekking://compare/{slug}`
- **Guided prompts:** `create-nepal-trip-folder`, `compare-nepal-routes`, `verify-agency-quote`

## Privacy, safety & ownership

- Strictly read-only and stateless (zero database writes, zero user accounts, zero private agency PII, zero unpublished drafts).
- Deterministic PHP safety rules never rely on generative output.
- Planning information only; confirm final rates, inclusions, permits, and trail conditions directly with a government-licensed Nepali agency.
- Product and asset of [LastDoor](https://lastdoorsolutions.com/). Support, corrections, and removal requests (24 to 72 hours): `support@lastdoorsolutions.com`.
- [Privacy Policy](https://nepaltrekking.ai/privacy/) | [Terms of Use](https://nepaltrekking.ai/terms/) | [Methodology](https://nepaltrekking.ai/about/methodology/)
