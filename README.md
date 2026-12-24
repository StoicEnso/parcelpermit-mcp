# ParcelPermit MCP server

[![ParcelPermit MCP connector](https://glama.ai/mcp/connectors/com.parcelpermit/permits-radar/badges/score.svg)](https://glama.ai/mcp/connectors/com.parcelpermit/permits-radar)

Search public US building permits, declared project valuations, contractor permit histories, and municipal zoning districts across 20 major US metros directly from your AI assistant or agent.

Every response includes source freshness status (`sourceStatus`) and direct municipal `.gov` source URLs when available so commercial contractors, brokers, developers, and analysts can verify filings against official city records.

- **Endpoint (Streamable HTTP):** `https://parcelpermit.com/mcp`
- **Auth:** none required for read-only public access (30 req/min/IP).
- **Registry ID:** `com.parcelpermit/permits-radar`
- **API (OpenAPI 3.1):** https://parcelpermit.com/openapi.json
- **Agent Skill:** https://parcelpermit.com/SKILL.md
- **Server Card:** https://parcelpermit.com/.well-known/mcp.json
- **MCP Server Card (SEP-1649):** https://parcelpermit.com/.well-known/mcp/server-card.json
- **Google A2A Agent Card:** https://parcelpermit.com/.well-known/agent.json (alias: https://parcelpermit.com/.well-known/agent-card.json)
- **Glama Connector:** https://glama.ai/mcp/connectors/com.parcelpermit/permits-radar
- **LLM Reference:** https://parcelpermit.com/llms.txt

## Connect

In Claude (Settings -> Connectors -> Add custom connector), ChatGPT, Cursor, VS Code, or any MCP client supporting Streamable HTTP (`2025-03-26`), add a remote server with the URL `https://parcelpermit.com/mcp`.

```json
{
  "mcpServers": {
    "parcelpermit": {
      "type": "http",
      "url": "https://parcelpermit.com/mcp"
    }
  }
}
```

## Tools (3, all read-only)

| Tool | What it does |
| :--- | :--- |
| `lookup_metro_permits` | Look up current public building permits for a supported US metro or ZIP code (`metro`, optional `query`). Returns `sourceStatus`, `syncedLabel`, and up to 20 normalized permit records with municipal source links. |
| `contractor_permit_history` | Read public permit filing history for a contractor name in one supported metro (`metro`, `contractor`). Returns `source` (`database` or `verified_snapshot`) and up to 20 matching records. |
| `zoning_summary` | Read municipal zoning district details near an address or ZIP code (`metro`, `query`). Returns `sourceStatus` and direct municipal source links. |

## Supported US Metros (20)

`nyc`, `chicago`, `austin`, `seattle`, `san-francisco`, `los-angeles`, `dallas`, `denver`, `new-orleans`, `boston`, `philadelphia`, `miami-dade`, `charlotte`, `nashville`, `minneapolis`, `washington-dc`, `fort-worth`, `columbus`, `phoenix`, `cincinnati`

## Client Setup Snippets

### Cursor / Windsurf / Antigravity (`mcp_config.json`)

```json
{
  "mcpServers": {
    "parcelpermit": {
      "url": "https://parcelpermit.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "parcelpermit": {
      "type": "http",
      "url": "https://parcelpermit.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http parcelpermit https://parcelpermit.com/mcp
```

## Open Dataset, Research Guide & Glama Listing

- **Glama Connector:** [https://glama.ai/mcp/connectors/com.parcelpermit/permits-radar](https://glama.ai/mcp/connectors/com.parcelpermit/permits-radar) (inspect tool quality score and test live via MCP Inspector)
- **Research Guide:** [Municipal Building Permit APIs Across 20 US Metros](https://parcelpermit.com/guides/municipal-building-permit-apis-20-metros)
- **Remote MCP Setup Guide:** [Building Permit Remote MCP Server Guide](https://parcelpermit.com/guides/building-permit-remote-mcp-server)
- **Exclusive Metro Feeds:** [Exclusive Trade Metro Feed](https://parcelpermit.com/exclusive-trade-metro-feed)
- **Commercial Trade Hubs:** [Commercial TI Leads](https://parcelpermit.com/commercial-ti-leads) | [Solar Permit Leads](https://parcelpermit.com/solar-permit-leads) | [Commercial Roofing Permit Leads](https://parcelpermit.com/commercial-roofing-permit-leads)
- **Open Dataset (CC BY 4.0):** [StoicEnso/us-metro-building-permits-dataset (CC BY 4.0)](https://github.com/StoicEnso/us-metro-building-permits-dataset)

## Video Walkthroughs

Channel: [ParcelPermit on YouTube (`@ParcelPermitApp`)](https://www.youtube.com/channel/UCCuKNoPJjGQOBPkbhyMf8uw)

- [Best Building Permit Lead Databases Across 20 US Metros (2027)](https://youtu.be/90TuHS3bO3o) (20-metro schema comparison, free `/leads` lookup, Remote MCP connector, and open dataset overview)
- [Find Fresh $100k+ Contractor Permits Before Competitors #shorts](https://youtube.com/shorts/OQeLNI16EPE) (60-second Short covering fresh municipal permit filings and free `/leads` search)
- [Free US Building Permit Remote MCP Server (20 Metros, Zero API Key Required)](https://www.youtube.com/watch?v=aELUgTMZjj4) (zero-API-key Remote MCP setup across 20 US metros for Claude Code, Cursor, and AI agents)
- [Commercial HVAC Building Permit Leads & 20-Metro Municipal Permit API (ParcelPermit)](https://www.youtube.com/watch?v=NSRm_JOuSYQ) (walkthrough of [commercial HVAC permit leads](https://parcelpermit.com/commercial-hvac-permit-leads) and the [20-metro municipal building permit API guide](https://parcelpermit.com/guides/municipal-building-permit-apis-20-metros))
- [Commercial Tenant Improvement Permit Leads San Francisco (Live SF DBI Filings, 2 Seats Max)](https://www.youtube.com/watch?v=dPGCxMWh7AI) (walkthrough of [San Francisco commercial TI permit leads](https://parcelpermit.com/leads/san-francisco/commercial-ti) with live SF DBI filings and a 2-seat metro cap)

## Example prompts

- "Look up recent building permits in austin for ZIP 78704 and include the official city source URLs."
- "Check public zoning details for 60614 in chicago and note whether the data is live or snapshot."
- "Pull contractor permit history in nyc for a named general contractor before bidding."

## Agent Skill

This repository includes `SKILL.md` for Agent Skills compatible clients and `package.json` metadata alongside `mcp.json` and `server.json`.

Operated by **Luli Labs Limited** (UK Company No. 16050221), an independent public-record platform not affiliated with any municipal building department. Contact: hello@parcelpermit.com.
