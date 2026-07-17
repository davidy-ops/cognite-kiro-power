---
name: "cognite"
displayName: "Cognite Data Fusion"
description: "Build integrations, data models, and applications on Cognite Data Fusion (CDF) with live access to Cognite's documentation, API reference, and SDKs. Covers data modeling, authentication, Python/JavaScript SDKs, CDF Toolkit, and deployment."
keywords: ["cognite", "cdf", "cognite data fusion", "data modeling", "industrial data", "cognite sdk", "cdf toolkit"]
author: "Community"
---

# Cognite Data Fusion

## Overview

Cognite Data Fusion (CDF) is an industrial DataOps platform that turns industrial data into a structured, contextualized knowledge graph. This power connects your agent to Cognite's official documentation MCP server, giving it live, up-to-date access to guides, API references, and OpenAPI specs instead of relying on stale training data.

Use this power when working on:
- CDF data modeling (containers, views, data models, spaces, instances)
- Authentication and access management (OIDC, Entra ID, groups/capabilities)
- Python SDK (`cognite-sdk`) or JavaScript SDK (`@cognite/sdk`) integration
- REST API usage, pagination, filtering, and error handling
- CDF Toolkit (infrastructure as code for CDF resources)
- Data integration: extractors, transformations, RAW, data workflows
- Deployment and CI/CD patterns for CDF projects

## Available MCP Servers

### cognite-docs

Remote, read-only documentation server hosted by Cognite. No authentication or API key required — it only serves public documentation content, it does not access your CDF project, source code, or credentials.

**Tools:**

1. `search_cognite_docs`
   - **Use for:** broad or conceptual questions ("how does data modeling work in CDF?", "how do I authenticate the Python SDK?")
   - **Params:** `query` (string, required), `language` (string, optional — defaults to `en`)
   - Returns titled excerpts with direct links to documentation pages.

2. `query_docs_filesystem_cognite_docs`
   - **Use for:** exact keyword/regex search, reading a full page you already know the path to, browsing structure, or reading OpenAPI specs for exact parameter details.
   - **Params:** `command` (string, required) — a shell-like command run against a virtualized, read-only filesystem of the docs.
   - Supports: `rg`, `grep`, `find`, `tree`, `ls`, `cat`, `head`, `tail`, `stat`, `wc`, `sort`, `uniq`, `cut`, `sed`, `awk`, `jq`.
   - Each call is stateless (working directory resets to `/` every call). Chain with `&&` or use absolute paths.
   - To read a page, append `.mdx` to its URL path, e.g. `/quickstart` -> `head -200 /quickstart.mdx`.

## Tool Usage Examples

**Broad question:**
```
search_cognite_docs(query="how to authenticate Python SDK with Entra ID")
```

**Read a specific page in full:**
```
query_docs_filesystem_cognite_docs(command="cat /dev/sdks/python/python_auth_oidc.mdx")
```

**Find exact API parameter names across the OpenAPI spec:**
```
query_docs_filesystem_cognite_docs(command="rg -C 3 'externalId' /api-reference/")
```

**Explore doc structure before diving in:**
```
query_docs_filesystem_cognite_docs(command="tree / -L 2")
```

## Common Workflows

### Workflow: Set up Python SDK authentication
1. `search_cognite_docs(query="authenticate Python SDK Entra ID")` to find the right guide.
2. `query_docs_filesystem_cognite_docs(command="cat /dev/sdks/python/python_auth_oidc.mdx")` to read the full guide.
3. Apply the client credentials / interactive / device code flow shown, using placeholders for secrets (never hardcode real credentials in code).

### Workflow: Design a data model
1. `search_cognite_docs(query="containers views data models CDF")`.
2. Read `/cdf/dm/dm_concepts/dm_containers_views_datamodels.mdx` for the concepts.
3. Check `/cdf/dm/dm_graphql/dm_data_modeling_language.mdx` if using DML/GraphQL-based definitions.

### Workflow: Look up an exact API endpoint or field
1. `query_docs_filesystem_cognite_docs(command="rg -il '<endpoint or field name>' /api-reference/")`.
2. `cat` the matched OpenAPI concept file for full parameter details.

### Workflow: Deploy resources with CDF Toolkit
1. `search_cognite_docs(query="CDF Toolkit deploy resources")`.
2. Read `/cdf/deploy/cdf_toolkit/index.mdx` and the YAML resource library reference at `/cdf/deploy/cdf_toolkit/references/resource_library.mdx`.

## Best Practices

- Always consult the docs via these tools before answering CDF-specific questions — CDF APIs and SDKs evolve frequently, and training data may be outdated.
- Prefer `search_cognite_docs` first for discovery, then `query_docs_filesystem_cognite_docs` to pull exact detail once you know the page.
- When citing information, reference the documentation page path/link returned by the tools.
- Use placeholders for secrets (API keys, client secrets, tenant IDs) in any code examples — never hardcode real credentials.
- Note version-specific behavior when relevant (e.g., SDK v1.x vs v2.x/v3.x migration differences for the JavaScript SDK).

## Troubleshooting

**Tool returns no results:** Rephrase the `search_cognite_docs` query to be more specific, or browse with `tree` / `ls` in `query_docs_filesystem_cognite_docs` to find the right section.

**Page path not found with `cat`/`head`:** Confirm the exact path using `search_cognite_docs` first — the returned link (minus the `.mdx` extension) is the path to use.

**MCP server not responding:** The server is hosted remotely at `https://docs.cognite.com/mcp` with no auth. If it's unreachable, check network connectivity — there's nothing to authenticate or configure locally.
