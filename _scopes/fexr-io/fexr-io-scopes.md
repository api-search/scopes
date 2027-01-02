---
authorization_urls: []
description: ''
docs: https://fexr.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Fexr Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Fexr publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fexr API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fexr
provider_slug: fexr-io
schemes: []
scope_count: 3
scope_names:
- mcp:connect
- mcp:trade
- offline_access
scopes:
- description: Connect to the Fexr MCP server (scopes_supported on the protected-resource document for https://api.fexr.io/v1/mcp).
  flows: []
  scope: mcp:connect
- description: Trading tools on https://api.fexr.io/mcp/trade (Fexr Plus mandate).
  flows: []
  scope: mcp:trade
- description: Refresh tokens (refresh_token grant is supported).
  flows: []
  scope: offline_access
slug: fexr-io-scopes
source_filename: fexr-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.fexr.io/.well-known/oauth-authorization-server\n- https://api.fexr.io/.well-known/oauth-protected-resource\ndocs: https://fexr.io/mcp\nscopes:\n- name: mcp:connect\n  description: Connect to the Fexr MCP server (scopes_supported on the protected-resource document for https://api.fexr.io/v1/mcp).\n- name: mcp:trade\n  description: Trading tools on https://api.fexr.io/mcp/trade (Fexr Plus mandate).\n- name: offline_access\n  description: Refresh tokens (refresh_token grant is supported).\n"
source_yaml_url: https://artifacts.apis.io/fexr-io/scopes/fexr-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Cryptocurrency
- Trading
- Wallets
- AI Agents
- MCP
- Market Data
- x402
- Webhook
- DeFi
token_bound: false
token_urls: []
---
