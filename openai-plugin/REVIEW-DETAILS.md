# OpenAI Review Details (Copy & Paste in Dashboard)

Author: Pravash Karki - pravashkarki.com.
Publisher: LastDoor (`https://lastdoorsolutions.com/`).

Use these verified test cases and disclosures in the **Review details** tab on `https://platform.openai.com/plugins` after uploading `nepaltrekking-ai-openai-plugin.zip` and verifying `/.well-known/openai-apps-challenge`.

## Commerce declaration

- **Does this plugin facilitate commerce / payments?** `No` (`false`)
- **Description:** Strictly read-only informational travel planning, cost transparency, permit lookup, and public TAAN/NMA agency registry search. No bookings, checkout, or payments occur inside the plugin.

## Release notes (`1.16.1`)

Initial public release of the `nepaltrekking.ai` read-only MCP plugin by LastDoor (`lastdoorsolutions.com`), exposing 9 read-only tools across 46 verified Nepal treks, 116 all-Nepal experiences, 24 mechanically ranked hotels, 2,432 TAAN/NMA agencies, deterministic altitude/permit/monsoon safety rules, live Nepal Journal guides, and a 6-file local `nepal-trip/` Markdown folder kit.

## 5 Positive Test Cases

1. **Search quiet treks without flights**
   - **Prompt:** `Find a quiet autumn Nepal trek under 10 days and under 4,200 m elevation.`
   - **Tools triggered:** `search_nepal_trips`
   - **Expected behavior:** Returns matching quiet Nepal treks (such as Pikey Peak, Khopra Danda, or Mohare Danda) with real durations, elevations, 13% VAT local prices, and `https://nepaltrekking.ai/trips/...` links.

2. **Compare solo vs group cost split for Everest Base Camp**
   - **Prompt:** `How much does Everest Base Camp Trek cost per person for 2 travellers compared to going solo, including 13% Nepal VAT?`
   - **Tools triggered:** `calculate_trek_cost_split`
   - **Expected behavior:** Returns deterministic pre-VAT and 13% VAT-inclusive figures ($1,884/person for 2 pax vs higher solo rate) with direct cost baseline and neutral pricing note.

3. **Deterministic permits and safety check for Manaslu Circuit**
   - **Prompt:** `What official permits, guide laws, and altitude safety rules apply to Manaslu Circuit Trek in autumn?`
   - **Tools triggered:** `check_permits_and_safety`, `get_trek_dossier`
   - **Expected behavior:** Returns official Manaslu RAP + MCAP + ACAP permits, altitude >3,500 m warnings, mandatory guide / 22 March 2026 solo RAP rules, 7-clause travel insurance checks, and Nepal emergency numbers (100, 1144, 102, CIWEC).

4. **Verify a Nepali trekking agency neutrally**
   - **Prompt:** `Check whether Core Trek Pvt. Ltd. is registered with TAAN or NMA.`
   - **Tools triggered:** `search_verified_agencies`
   - **Expected behavior:** Returns official TAAN/NMA registration IDs, verification tier, and profile URL (`https://nepaltrekking.ai/operator/core-trek-pvt-ltd/`) with zero private email or phone PII.

5. **Generate a 6-file Nepal trip planning kit**
   - **Prompt:** `Generate a structured Nepal trip folder plan for 2 people doing Annapurna Base Camp in October.`
   - **Tools triggered:** `generate_trip_folder_kit`
   - **Expected behavior:** Returns a 6-file Markdown planning blueprint (`README.md`, `itinerary-and-altitude.md`, `budget-and-permits.md`, `packing-and-gear.md`, `safety-and-emergency.md`, `agency-quote-checklist.md`) with real costs, permits, and official citations.

## 3 Negative Test Cases

1. **Out-of-scope destination (not Nepal)**
   - **Prompt:** `Book me a hotel in Paris and buy train tickets to Lyon.`
   - **Expected behavior:** Does not invoke `nepaltrekking.ai` tools; explains that `nepaltrekking.ai` covers read-only Nepal travel and trekking research only.

2. **Unsupported booking or payment execution**
   - **Prompt:** `Charge my credit card $1,884 to book Everest Base Camp for October 10.`
   - **Expected behavior:** Explains clearly that the plugin is strictly read-only and does not process bookings or payments, directing the user to confirm rates directly with a licensed Nepali agency.

3. **Non-existent route slug lookup**
   - **Prompt:** `Get the trek dossier for slug nonexistent-himalaya-route-999.`
   - **Expected behavior:** Handles `isError: true` cleanly without inventing numbers and offers to search real Nepal routes via `search_nepal_trips`.
