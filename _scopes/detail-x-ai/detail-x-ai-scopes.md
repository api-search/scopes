---
api_specs:
- filename: detail-x-ai-openapi.yml
  format: yaml
  label: Detail-X Public API
  slug: detail-x-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detail-x-ai/openapi/detail-x-ai-openapi.yml
authorization_urls: []
description: ''
docs: https://www.detail-x.ai/help/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Detail-X Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Detail-X publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Detail-X API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Detail-X
provider_slug: detail-x-ai
schemes: []
scope_count: 5
scope_names:
- read
- upload
- generate
- delete
- mcp
scopes:
- description: GET /auth/me · /developer/generations/{id} · /uploads · /generations · /generation-history · /billing/transactions · /upload-policy
  flows: []
  scope: read
- description: /upload-sessions
  flows: []
  scope: upload
- description: POST /developer/generations · /generation-estimates · /generations
  flows: []
  scope: generate
- description: DELETE /uploads/{id} · /generations/{id}
  flows: []
  scope: delete
- description: scopes_supported in the protected-resource and authorization-server metadata.
  flows: []
  scope: mcp
slug: detail-x-ai-scopes
source_filename: detail-x-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.detail-x.ai/help/api/authentication\n- https://www.detail-x.ai/.well-known/oauth-protected-resource\ndocs: https://www.detail-x.ai/help/api/authentication\nscopes:\n- name: read\n  surface: REST API key permission\n  description: GET /auth/me · /developer/generations/{id} · /uploads · /generations · /generation-history · /billing/transactions\n    · /upload-policy\n- name: upload\n  surface: REST API key permission\n  description: /upload-sessions\n- name: generate\n  surface: REST API key permission\n  description: POST /developer/generations · /generation-estimates · /generations\n- name: delete\n  surface: REST API key permission\n  description: DELETE /uploads/{id} · /generations/{id}\n- name: mcp\n  surface: OAuth 2.1 scope for the remote MCP server\n  description: scopes_supported in the protected-resource and authorization-server metadata.\n"
source_yaml_url: https://artifacts.apis.io/detail-x-ai/scopes/detail-x-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Video
- Video Upscaling
- Artificial Intelligence
- Super Resolution
- Frame Interpolation
- Media Processing
- MCP
token_bound: false
token_urls: []
---
