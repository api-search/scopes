---
authorization_urls: []
description: ''
docs: https://playthru.io/learn/assistants/mcp-server-overview
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PlayThru Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PlayThru publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PlayThru API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PlayThru
provider_slug: playthru-io
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the PlayThru remote MCP server (resource https://playthru.io/mcp).
  flows: []
  scope: mcp
- description: Only clients granted offline_access get a rotating refresh token (pt_rt_...) valid for 90 days.
  flows: []
  scope: offline_access
slug: playthru-io-scopes
source_filename: playthru-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://playthru.io/.well-known/oauth-protected-resource\n- https://playthru.io/.well-known/oauth-authorization-server\ndocs: https://playthru.io/learn/assistants/mcp-server-overview\nscopes:\n- name: mcp\n  description: Access to the PlayThru remote MCP server (resource https://playthru.io/mcp).\n- name: offline_access\n  description: Only clients granted offline_access get a rotating refresh token (pt_rt_...) valid for 90 days.\n"
source_yaml_url: https://artifacts.apis.io/playthru-io/scopes/playthru-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Sports Betting
- Odds
- Arbitrage
- Alerts
- MCP
- OAuth 2.1
token_bound: false
token_urls: []
---
