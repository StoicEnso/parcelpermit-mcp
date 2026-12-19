---
name: parcelpermit-permits-radar
description: Query public US building permits, declared project valuations, contractor permit histories, and municipal zoning districts across 20 major US metros via ParcelPermit's read-only Remote MCP server (https://parcelpermit.com/mcp).
---

# ParcelPermit: US Building Permits & Zoning Radar Skill

Use this skill when a user asks to inspect active building permits, commercial tenant improvement filings, trade-specific projects, contractor filing histories, or municipal zoning districts across supported US metro hubs.

## Remote MCP Endpoint (Streamable HTTP `2025-03-26`, Read-Only, No Auth)

- **Endpoint:** `https://parcelpermit.com/mcp`
- **Discovery Card:** `https://parcelpermit.com/.well-known/mcp.json`
- **Glama Connector:** `https://glama.ai/mcp/connectors/com.parcelpermit/permits-radar`
- **OpenAPI 3.1 Spec:** `https://parcelpermit.com/openapi.json`
- **LLM Reference Docs:** `https://parcelpermit.com/llms.txt` and `https://parcelpermit.com/llms-full.txt`
- **Protocol Flow:** Send JSON-RPC 2.0 `initialize`, then `tools/list` and `tools/call` over HTTPS POST.
- **Rate Limit & Scope:** 30 requests / minute / IP; strictly read-only (zero write or permit-filing tools are offered).

## Supported US Metro Slugs (20 Metros)

`nyc`, `chicago`, `austin`, `seattle`, `san-francisco`, `los-angeles`, `dallas`, `denver`, `new-orleans`, `boston`, `philadelphia`, `miami-dade`, `charlotte`, `nashville`, `minneapolis`, `washington-dc`, `fort-worth`, `columbus`, `phoenix`, `cincinnati`

## Available Read-Only Tools

1. **`lookup_metro_permits`** (`metro` required, `query` optional address, ZIP, or keyword)
   - Queries current public building permits for a supported US metro or ZIP code.
   - Returns `sourceStatus`, `syncedLabel`, and up to 20 normalized permit records (`permitNumber`, `address`, `trade`, `status`, `valuationUsd`, and direct municipal `sourceUrl`).
2. **`contractor_permit_history`** (`metro` required, `contractor` required, min 2 chars)
   - Looks up public permit filing history for a contractor name inside one supported metro.
   - Returns `source` (`database` or `verified_snapshot`) and up to 20 matching permit or contractor records with municipal source links when available.
3. **`zoning_summary`** (`metro` required, `query` required address or ZIP)
   - Returns municipal zoning classification details near a requested address or ZIP code along with `sourceStatus` and municipal `sourceUrl`.

## Example Prompts

- "Look up recent building permits in `austin` for ZIP `78704` and cite the official city source URLs."
- "Check public zoning details for `60614` in `chicago` and confirm whether the response came from a live municipal API or a verified snapshot."
- "Pull contractor permit history in `nyc` for a named general contractor before bidding."

## Verification & Citation Guidelines

- Always check `sourceStatus` (and `syncedLabel` or `source`) before quoting figures: a `verified_snapshot` is dated and may lag behind a live municipal Socrata, ArcGIS, CKAN, or Carto API response.
- Preserve direct municipal `.gov` `sourceUrl` citations alongside permit numbers and declared valuations.
- Coverage is strictly the 20 listed US metro slugs above; never extrapolate or fabricate filings for unsupported cities or rural counties.
- Operated by **Luli Labs Limited** (UK Co. `16050221`, `hello@parcelpermit.com`).
