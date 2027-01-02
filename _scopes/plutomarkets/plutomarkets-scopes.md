---
authorization_urls: []
description: ''
docs: https://pluto.markets/produkter/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Pluto.markets Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pluto.markets publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pluto.markets API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pluto.markets
provider_slug: plutomarkets
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:trade
scopes:
- description: Read access to the customer's Pluto account through the MCP server (holdings, value, orders, dividends, instrument search). The product page states the AI can only read by default.
  flows: []
  scope: mcp:read
- description: Lets the agent prepare trade proposals and Collection actions; the customer opts in with a checkbox when connecting and must still approve every trade in the Pluto app.
  flows: []
  scope: mcp:trade
slug: plutomarkets-scopes
source_filename: plutomarkets-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://mcp.prod.pluto.markets/.well-known/oauth-authorization-server\ndocs: https://pluto.markets/produkter/mcp\nscopes:\n- name: mcp:read\n  description: Read access to the customer's Pluto account through the MCP server (holdings, value, orders, dividends, instrument search). The product page states the AI can only read by default.\n  evidence: scopes_supported in https://mcp.prod.pluto.markets/.well-known/oauth-protected-resource/mcp (HTTP 200); default scope in the 401 challenge\n- name: mcp:trade\n  description: Lets the agent prepare trade proposals and Collection actions; the customer opts in with a checkbox when connecting and must still approve every trade in the Pluto app.\n  evidence: scopes_supported in https://mcp.prod.pluto.markets/.well-known/oauth-authorization-server (HTTP 200)\n"
source_yaml_url: https://artifacts.apis.io/plutomarkets/scopes/plutomarkets-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Investing
- Brokerage
- Stocks
- ETFs
- Cryptocurrency
- Fintech
- MCP
- Denmark
- Agentic Investing
token_bound: false
token_urls: []
---
