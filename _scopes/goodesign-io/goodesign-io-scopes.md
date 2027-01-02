---
authorization_urls: []
description: ''
docs: https://www.goodesign.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Goodesign Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Goodesign publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Goodesign API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Goodesign
provider_slug: goodesign-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:upload
- mcp:generate
scopes:
- description: Required by MCP tools list_tools, list_styles, get_account_status and get_generation_job (per the tool table on www.goodesign.io/mcp).
  flows: []
  scope: mcp:read
- description: Listed in scopes_supported of the protected-resource and authorization-server metadata; the docs describe image upload staging via /api/mcp/upload but do not map this scope in the tool table.
  flows: []
  scope: mcp:upload
- description: Required by credit-consuming tools edit_room_photo and generate_product_scene.
  flows: []
  scope: mcp:generate
slug: goodesign-io-scopes
source_filename: goodesign-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://www.goodesign.io/.well-known/oauth-protected-resource\ndocs: https://www.goodesign.io/mcp\nname: Goodesign OAuth scopes\nscopes:\n- name: mcp:read\n  description: Required by MCP tools list_tools, list_styles, get_account_status and get_generation_job (per the tool table on www.goodesign.io/mcp).\n  tools: [list_tools, list_styles, get_account_status, get_generation_job]\n- name: mcp:upload\n  description: Listed in scopes_supported of the protected-resource and authorization-server metadata; the docs describe image upload staging via /api/mcp/upload but do not map this scope in the tool table.\n  tools: []\n- name: mcp:generate\n  description: Required by credit-consuming tools edit_room_photo and generate_product_scene.\n  tools: [edit_room_photo, generate_product_scene]\n"
source_yaml_url: https://artifacts.apis.io/goodesign-io/scopes/goodesign-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Interior Design
- Virtual Staging
- Real Estate
- Image Generation
- Product Photography
- MCP
token_bound: false
token_urls: []
---
