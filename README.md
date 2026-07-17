# Immo Spot MCP

[Immo Spot](https://immo-spot.com) is a French real estate SaaS aggregating ~40 official French
open data sources — DVF+ (real transaction records), cadastre, DPE energy ratings, natural and
technological risk zones, urban planning rules (PLU), building permits, and more.

This repository is **not source code** — Immo Spot is a closed-source hosted SaaS. It exists as a
public reference point for MCP directories that require a repository link, and to document the
server for anyone evaluating it.

## Server details

- **Documentation:** https://immo-spot.com/mcp-server-data-immobilier
- **Endpoint:** `https://immo-spot.com/mcp/user` (Streamable HTTP)
- **Auth:** Bearer token, obtained from your Immo Spot account dashboard after signup (free trial
  available)
- **OpenAPI spec:** https://immo-spot.com/openapi.yaml
- **Official MCP registry entry:** `com.immo-spot/mcp`

See [`server.json`](./server.json) for the full machine-readable manifest (same format used to
publish to the [official MCP registry](https://registry.modelcontextprotocol.io)).

## Data sources

All data stays traceable back to its official source agency: DGFiP/Cerema (DVF+), ADEME (DPE),
IGN (cadastre), Géorisques (risks), and other French public administrations.


## Smithery

- Integrate this MCP server using Smithery : https://smithery.ai/servers/helori/immo-spot

- Smithery usage : [![smithery badge](https://smithery.ai/badge/helori/immo-spot)](https://smithery.ai/servers/helori/immo-spot)