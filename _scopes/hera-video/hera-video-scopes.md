---
api_specs:
- filename: hera-video-files-api-openapi.yml
  format: yaml
  label: Hera Files API
  slug: hera-video-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hera-video/openapi/hera-video-files-api-openapi.yml
- filename: hera-video-videos-api-openapi.yml
  format: yaml
  label: Hera Videos API
  slug: hera-video-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hera-video/openapi/hera-video-videos-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.hera.video/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hera Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Hera publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hera API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hera
provider_slug: hera-video
schemes: []
scope_count: 3
scope_names:
- read
- write
- offline_access
scopes:
- description: See your videos, canvases, brand kits and account.
  flows: []
  scope: read
- description: Create and generate; uses your credits. Also allows changing canvas link sharing via hera_update_canvas.
  flows: []
  scope: write
- description: Stay connected (refresh tokens).
  flows: []
  scope: offline_access
slug: hera-video-scopes
source_filename: hera-video-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.hera.video/mcp-server\ndocs: https://docs.hera.video/mcp-server\napplies_to: Hera MCP server OAuth 2.1 (https://mcp.hera.video/mcp); the REST OpenAPI declares no oauth2 scheme.\nscopes:\n- name: read\n  description: See your videos, canvases, brand kits and account.\n- name: write\n  description: Create and generate; uses your credits. Also allows changing canvas link sharing via hera_update_canvas.\n- name: offline_access\n  description: Stay connected (refresh tokens).\nnotes: API keys carry every scope. A connection without `write` gets the `insufficient_scope` error on write tools.\n"
source_yaml_url: https://artifacts.apis.io/hera-video/scopes/hera-video-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Video
- Motion Graphics
- Generative AI
- Design
- MCP
token_bound: false
token_urls: []
---
