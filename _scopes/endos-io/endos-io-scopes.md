---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Endos Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Endos publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Endos API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Endos
provider_slug: endos-io
schemes: []
scope_count: 2
scope_names:
- tools
- offline_access
scopes:
- description: Access to the Endos MCP tools at https://app.endos.io/mcp (scopes_supported of the protected resource).
  flows: []
  scope: tools
- description: Issue a refresh token (advertised by the authorization server).
  flows: []
  scope: offline_access
slug: endos-io-scopes
source_filename: endos-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.endos.io/.well-known/oauth-authorization-server; https://app.endos.io/.well-known/oauth-protected-resource\nscopes:\n- name: tools\n  description: Access to the Endos MCP tools at https://app.endos.io/mcp (scopes_supported of the protected resource).\n- name: offline_access\n  description: Issue a refresh token (advertised by the authorization server).\n"
source_yaml_url: https://artifacts.apis.io/endos-io/scopes/endos-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- MCP
- AI Agents
- Agent Security
- Governance
- OAuth
- x402
- Data Loss Prevention
token_bound: false
token_urls: []
---
