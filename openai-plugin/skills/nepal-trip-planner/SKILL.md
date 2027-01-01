---
name: nepal-trip-planner
description: Plan a Nepal trek, road trip, safari, pilgrimage, or wellness stay using verified live data from the nepaltrekking.ai MCP server, and create a private local nepal-trip/ Markdown folder to refine itinerary, budget, packing, safety, and agency quotes.
---

# Nepal Trip Planner (`nepaltrekking.ai`)

Author: Pravash Karki - pravashkarki.com.

Connects any MCP-compatible agent (Claude Code, Claude Desktop, Cursor, VS Code, Antigravity) to the free, read-only public MCP server at `https://nepaltrekking.ai/mcp` (zero API key, zero login) to build and maintain a private local `nepal-trip/` folder on the traveller's own machine.

## Connect once

- **Streamable HTTP MCP URL:** `https://nepaltrekking.ai/mcp`
- **Claude Code:** `claude mcp add --transport http nepaltrekking https://nepaltrekking.ai/mcp`
- **MCP Server Card:** `https://nepaltrekking.ai/mcp/server-card`
- **Plain Markdown fallback (if MCP is unavailable):** `https://nepaltrekking.ai/llms.txt`

## Workflow

1. **Discover verified options:** Call `search_nepal_trips` with the traveller's month/season, available days, province/region, altitude comfort, crowd preference (`quiet`, `moderate`, `popular`), or budget.
2. **Verify costs and safety deterministically:**
   - Call `get_trek_dossier` or `get_experience_dossier` for the top 2 to 3 shortlisted routes.
   - Call `calculate_trek_cost_split` for the exact party size (`1` to `12`) so both solo and shared local VAT-inclusive costs are clear.
   - Call `check_permits_and_safety` for official permit tariffs, altitude warnings above 3,500 m, April 2023 guide rules, 22 March 2026 solo RAP rules, monsoon advisories, 7-clause travel insurance checks, and Nepal emergency numbers (`100`, `1144`, `102`, CIWEC).
3. **Create the local trip folder (with user permission):**
   - Once the traveller picks a primary route (and optional add-on experiences), call `generate_trip_folder_kit`.
   - Ask the traveller for permission before creating files on their computer.
   - Save the 6 returned Markdown files inside their chosen local folder (`README.md`, `itinerary-and-altitude.md`, `budget-and-permits.md`, `packing-and-gear.md`, `safety-and-emergency.md`, `agency-quote-checklist.md`).
4. **Verify agencies, hotels, and logistics:**
   - Call `search_verified_agencies` before paying any deposit to check official TAAN/NMA registration IDs and cited public Scam Watch blocks.
   - Call `search_hotels_and_lodges` for mechanically ranked Kathmandu, Pokhara, Mustang, Khumbu, Chitwan, or Bardia stays (13% VAT and 2% Luxury Tax disclosed).
   - Call `search_journal_and_know_nepal` for Lukla vs Manthali flights, SIM cards, ATMs, visas, teahouse food/water, and regional guides.

## Guardrails

- Never invent trek prices, elevations, permit fees, or agency claims; cite the exact `nepaltrekking.ai` page and official authority `source_url` returned by each tool.
- Never soften deterministic altitude, monsoon, guide-law, or insurance safety advisories.
- Keep all personal notes, flight dates, and agency quote comparisons private inside the user's own local folder.
