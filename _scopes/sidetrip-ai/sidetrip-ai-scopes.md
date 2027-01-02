---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Sidetrip Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Sidetrip publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sidetrip API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sidetrip
provider_slug: sidetrip-ai
schemes: []
scope_count: 1
scope_names:
- mcp:read
scopes:
- description: Read access to the demo MCP server; the only value in scopes_supported of the protected-resource and authorization-server metadata on each demo host.
  flows: []
  scope: mcp:read
slug: sidetrip-ai-scopes
source_filename: sidetrip-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://demo-countries.sidetrip.ai/.well-known/oauth-protected-resource\nscopes:\n- name: mcp:read\n  description: Read access to the demo MCP server; the only value in scopes_supported of the protected-resource and authorization-server metadata on each demo host.\n  evidence:\n  - https://demo-countries.sidetrip.ai/.well-known/oauth-protected-resource\n  - https://demo-weather.sidetrip.ai/.well-known/oauth-protected-resource\n  - https://demo-hackernews.sidetrip.ai/.well-known/oauth-protected-resource\n  - https://demo-github.sidetrip.ai/.well-known/oauth-protected-resource\n  - https://demo-lacrm.sidetrip.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/sidetrip-ai/scopes/sidetrip-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- MCP
- AI Agents
- Connectors
- Integration
token_bound: false
token_urls: []
---
