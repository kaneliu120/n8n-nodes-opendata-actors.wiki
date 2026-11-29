# Quickstart

## Install the n8n node

In n8n open **Settings → Community Nodes → Install** and enter one of the packages:

| npm package | Nodes |
|---|---|
| `n8n-nodes-opendata-actors` | OpenData Actors Catalog plus the 10 dedicated nodes |
| `n8n-nodes-us-permits-licenses` | US Building Permits & Licenses |
| `n8n-nodes-thomasnet-suppliers` | Thomasnet Suppliers |
| `n8n-nodes-google-maps-leads-opendata` | Google Maps Leads |

All four are published to npm with provenance.

## Connect and run

1. Create an **Apify API** credential with your own Apify token.
2. Add the node, pick the Actor (catalog node) or fill the main inputs (dedicated node).
3. Set **Max Total Charge (USD)**; it is sent as Apify's `maxTotalChargeUsd` (default $1), so one run can never cost more than you set.
4. Set **Rows per Input**; it maps to the Actor's own `maxResults`, `maxItems` or `limit`.
5. Run. Every node adds flat `leadCompany`, `leadPhone`, `leadEmail`, `leadWebsite`, `leadCity`, `leadRegion`, `leadPostalCode` columns for CRMs and sheets.

Under an n8n AI Agent the nodes are usable as tools and return at most 25 slim rows.

## Templates without the community node

- `workflow-templates/n8n/`: one workflow per Actor plus a plain HTTP Request example and an AI Agent + MCP example.
- `workflow-templates/make/`: one Make blueprint per Actor (Run an Actor → Get Dataset Items) plus HubSpot, Slack and Google Sheets flows.
- `workflow-templates/clay/`: the input JSON for Clay's **Run Apify Actor** action for every Actor.

## Use the data in an AI assistant

The same sources are available to Claude and Gemini CLI through the remote MCP server `https://ai.opendata.best/mcp`. Setup: [Claude and Gemini MCP setup](https://github.com/kaneliu120/opendata-best-mcp/wiki/Claude-and-Gemini-MCP-Setup) · official guides [Claude](https://shop.opendata.best/pages/ai#ai-client-claude) and [Gemini](https://shop.opendata.best/pages/ai#ai-client-gemini).
