# Cognite Data Fusion — Kiro Power

A [Kiro Power](https://kiro.dev/docs/powers/) that connects your Kiro agent to Cognite Data Fusion's official documentation, so it always has live, up-to-date knowledge instead of relying on stale training data.

## What this power does

Cognite Data Fusion (CDF) is an industrial DataOps platform. This power gives the Kiro agent tools to search and read Cognite's official docs directly, covering:

- CDF data modeling (containers, views, data models, spaces, instances)
- Authentication and access management (OIDC, Entra ID, groups/capabilities)
- Python SDK (`cognite-sdk`) and JavaScript SDK (`@cognite/sdk`)
- REST API usage, pagination, filtering, error handling
- CDF Toolkit (infrastructure as code for CDF resources)
- Data integration: extractors, transformations, RAW, workflows
- Deployment and CI/CD patterns for CDF projects

## How it works

This is a **Guided MCP Power**: it ships an `mcp.json` that points to Cognite's remote, read-only documentation MCP server (`https://docs.cognite.com/mcp`). No API key or authentication is required — the server only serves public documentation and never touches your CDF project, source code, or credentials.

See [`POWER.md`](./POWER.md) for the full tool reference, usage examples, and workflows the agent follows.

## Installing

### From the Kiro Powers panel (once published)
1. Open the Powers panel in Kiro (Ghosty icon with the lightning bolt).
2. Search for "Cognite".
3. Click **Install**.

### Locally, for testing
1. Clone this repo.
2. In Kiro, install the power from this local directory path.
3. Ask the agent a Cognite-related question (e.g. "how do I authenticate the Python SDK against CDF?") to trigger it.

## Repository structure

```
.
├── POWER.md    # Power metadata + documentation the agent reads
├── mcp.json    # MCP server configuration
└── README.md   # This file
```

## License

See [LICENSE](./LICENSE).

## Contributing

Issues and PRs welcome. This power is community-maintained and not an official Cognite product.
