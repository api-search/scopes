---
authorization_urls: []
description: ''
docs: https://www.fluxtime.io/docs/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: FluxTime Scopes
name_suffix: OAuth Scopes
note: 'FluxTime does not document per-tool or per-resource OAuth scopes in its docs. Fine-grained permission control for the MCP connection is handled in Claude''s connector settings and in FluxTime''s own switch "Also let it make changes" rather than through named scopes. Source: https://www.fluxtime.io/docs/mcp/'
oauth_evidence: true
overview: 'FluxTime publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FluxTime API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FluxTime
provider_slug: fluxtime-io
schemes: []
scope_count: 2
scope_names:
- email
- offline_access
scopes:
- description: Scope listed in the FluxTime MCP server's RFC 9728 Protected Resource Metadata. Grants the MCP server the user's email as part of the OAuth identity.
  flows: []
  scope: email
- description: Scope listed in the FluxTime MCP server's RFC 9728 Protected Resource Metadata. Grants a refresh token so Claude can reconnect to FluxTime without interactive re-auth.
  flows: []
  scope: offline_access
slug: fluxtime-io-scopes
source_filename: fluxtime-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.fluxtime.io/.well-known/oauth-protected-resource\ndocs: https://www.fluxtime.io/docs/mcp/\nscopes:\n  - name: email\n    description: >-\n      Scope listed in the FluxTime MCP server's RFC 9728 Protected Resource\n      Metadata. Grants the MCP server the user's email as part of the OAuth\n      identity.\n  - name: offline_access\n    description: >-\n      Scope listed in the FluxTime MCP server's RFC 9728 Protected Resource\n      Metadata. Grants a refresh token so Claude can reconnect to FluxTime\n      without interactive re-auth.\nnote: >-\n  FluxTime does not document per-tool or per-resource OAuth scopes in its\n  docs. Fine-grained permission control for the MCP connection is handled in\n  Claude's connector settings and in FluxTime's own switch \"Also let it make\n  changes\" rather than through named scopes. Source:\n  https://www.fluxtime.io/docs/mcp/\n"
source_yaml_url: https://artifacts.apis.io/fluxtime-io/scopes/fluxtime-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Productivity
- Daily Planner
- Time Blocking
- Time Tracking
- Journaling
- Goals
- AI Planner
- Calendar
- Apple
- MCP
token_bound: false
token_urls: []
---
