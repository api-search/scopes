---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Klutch Scopes
name_suffix: OAuth Scopes
note: Scope names as advertised by the MCP resource's protected-resource metadata and the authorization server metadata. Klutch publishes no scope reference page, so no descriptions are given beyond the names.
oauth_evidence: true
overview: 'Klutch publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Klutch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Klutch
provider_slug: klutch-ai
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: ''
  flows: []
  scope: mcp:read
- description: ''
  flows: []
  scope: mcp:write
- description: ''
  flows: []
  scope: offline_access
slug: klutch-ai-scopes
source_filename: klutch-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource:\n- https://klutch.ai/.well-known/oauth-protected-resource/mcp\n- https://auth.klutch.ai/v1/apps/P2uszHKza2qUJJRkDPuDiELzxlFA/.well-known/openid-configuration\nnote: Scope names as advertised by the MCP resource's protected-resource metadata and the authorization server metadata.\n  Klutch publishes no scope reference page, so no descriptions are given beyond the names.\nscopes:\n- name: mcp:read\n  resource: https://klutch.ai/mcp\n  advertised_by: [protected-resource, authorization-server]\n- name: mcp:write\n  resource: https://klutch.ai/mcp\n  advertised_by: [protected-resource, authorization-server]\n- name: offline_access\n  advertised_by: [authorization-server]\n"
source_yaml_url: https://artifacts.apis.io/klutch-ai/scopes/klutch-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Construction
- Construction Management
- Artificial Intelligence
- AI Agents
- Estimating
- Project Management
- Procurement
token_bound: false
token_urls: []
---
