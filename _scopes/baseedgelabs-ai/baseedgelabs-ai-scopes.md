---
authorization_urls: []
description: ''
docs: https://baseedgelabs.ai/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BaseEdge Labs Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BaseEdge Labs publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BaseEdge Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BaseEdge Labs
provider_slug: baseedgelabs-ai
schemes: []
scope_count: 2
scope_names:
- mcp:read
- offline_access
scopes:
- description: 'Read access for the BaseEdge Labs Account MCP server: free presets plus presets of licensed strategies; cannot change anything in the account (per /connect).'
  flows: []
  scope: mcp:read
- description: Issue refresh tokens (advertised in scopes_supported).
  flows: []
  scope: offline_access
slug: baseedgelabs-ai-scopes
source_filename: baseedgelabs-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: BaseEdge Labs OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://app.baseedgelabs.ai/.well-known/oauth-authorization-server\ndocs: https://baseedgelabs.ai/connect\nscopes:\n- name: mcp:read\n  description: 'Read access for the BaseEdge Labs Account MCP server: free presets plus presets of licensed strategies; cannot change anything in the account (per /connect).'\n  resource: https://app.baseedgelabs.ai/mcp\n- name: offline_access\n  description: Issue refresh tokens (advertised in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/baseedgelabs-ai/scopes/baseedgelabs-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Trading
- TradingView
- Trading Strategies
- MCP
- Browser Extension
- Fintech
token_bound: false
token_urls: []
---
