---
authorization_urls: []
description: ''
docs: https://rdash.ai/privacy-policy/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: RDash Scopes
name_suffix: OAuth Scopes
note: Descriptions beyond the scope name are not published by RDash; the per-tool reading of mcp:tool:* is from the scope naming only.
oauth_evidence: true
overview: 'RDash publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the RDash API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RDash
provider_slug: rdash
schemes: []
scope_count: 5
scope_names:
- mcp
- mcp:read
- mcp:tool:ask_rdash
- mcp:tool:search_entities
- mcp:tool:search_help
scopes:
- description: Scope advertised by rdash.ai for the MCP protected resource https://rdash.ai/wp-json/mcp/mcp-oauth-server.
  flows: []
  scope: mcp
- description: Read access for the RDash MCP integration (the policy states the AI integrations are read-only).
  flows: []
  scope: mcp:read
- description: Permission to call the ask_rdash MCP tool.
  flows: []
  scope: mcp:tool:ask_rdash
- description: Permission to call the search_entities MCP tool.
  flows: []
  scope: mcp:tool:search_entities
- description: Permission to call the search_help MCP tool.
  flows: []
  scope: mcp:tool:search_help
slug: rdash-scopes
source_filename: rdash-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://api.rdash.io/.well-known/oauth-authorization-server\n- https://rdash.ai/.well-known/oauth-protected-resource\ndocs: https://rdash.ai/privacy-policy/\nscopes:\n- name: mcp\n  authorization_server: https://rdash.ai\n  description: Scope advertised by rdash.ai for the MCP protected resource https://rdash.ai/wp-json/mcp/mcp-oauth-server.\n- name: mcp:read\n  authorization_server: https://api.rdash.io\n  description: Read access for the RDash MCP integration (the policy states the AI integrations are read-only).\n- name: mcp:tool:ask_rdash\n  authorization_server: https://api.rdash.io\n  description: Permission to call the ask_rdash MCP tool.\n- name: mcp:tool:search_entities\n  authorization_server: https://api.rdash.io\n  description: Permission to call the search_entities MCP tool.\n- name: mcp:tool:search_help\n  authorization_server: https://api.rdash.io\n  description: Permission to call the search_help MCP tool.\n\
  note: Descriptions beyond the scope name are not published by RDash; the per-tool reading of mcp:tool:* is from the scope naming only.\n"
source_yaml_url: https://artifacts.apis.io/rdash/scopes/rdash-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Construction
- Construction Management
- Project Management
- Procurement
- Software-as-a-Service
- B2B
- MCP
token_bound: false
token_urls: []
---
