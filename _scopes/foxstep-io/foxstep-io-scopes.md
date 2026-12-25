---
authorization_urls: []
description: ''
docs: https://foxstep.io/docs/use-in-claude-and-chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Foxstep Scopes
name_suffix: OAuth Scopes
note: No OpenAPI exists; scopes are read from the published OAuth discovery documents. The protected-resource metadata for https://app.foxstep.io/api/mcp lists only guides:read; the authorization server lists five. The docs page names no scopes, so descriptions below are limited to what the docs say each surface does.
oauth_evidence: true
overview: 'Foxstep publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Foxstep API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Foxstep
provider_slug: foxstep-io
schemes: []
scope_count: 5
scope_names:
- guides:read
- tasks:read
- tasks:write
- processes:read
- processes:propose
scopes:
- description: Advertised in scopes_supported of the protected-resource metadata for the Remote Cloud MCP, whose documented tools (list_guides, search_public_guides, get_guide, get_step_image) are read-only.
  flows: []
  scope: guides:read
- description: Listed in the authorization server's scopes_supported; not described in the docs.
  flows: []
  scope: tasks:read
- description: Listed in the authorization server's scopes_supported; not described in the docs (apis.yml notes a second endpoint, /api/mcp/tasks, for masked private tasks and remote draft creation).
  flows: []
  scope: tasks:write
- description: Listed in the authorization server's scopes_supported; not described in the docs.
  flows: []
  scope: processes:read
- description: Listed in the authorization server's scopes_supported; not described in the docs.
  flows: []
  scope: processes:propose
slug: foxstep-io-scopes
source_filename: foxstep-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.foxstep.io/.well-known/oauth-authorization-server\ndocs: https://foxstep.io/docs/use-in-claude-and-chatgpt\nnote: No OpenAPI exists; scopes are read from the published OAuth discovery documents. The protected-resource metadata for https://app.foxstep.io/api/mcp lists only guides:read; the authorization server lists five. The docs page names no scopes, so descriptions below are limited to what the docs say each surface does.\nscopes:\n- name: guides:read\n  resource: https://app.foxstep.io/api/mcp\n  description: Advertised in scopes_supported of the protected-resource metadata for the Remote Cloud MCP, whose documented tools (list_guides, search_public_guides, get_guide, get_step_image) are read-only.\n  source: https://app.foxstep.io/.well-known/oauth-protected-resource\n- name: tasks:read\n  description: Listed in the authorization server's scopes_supported; not described in the docs.\n- name: tasks:write\n  description:\
  \ Listed in the authorization server's scopes_supported; not described in the docs (apis.yml notes a second endpoint, /api/mcp/tasks, for masked private tasks and remote draft creation).\n- name: processes:read\n  description: Listed in the authorization server's scopes_supported; not described in the docs.\n- name: processes:propose\n  description: Listed in the authorization server's scopes_supported; not described in the docs.\n"
source_yaml_url: https://artifacts.apis.io/foxstep-io/scopes/foxstep-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- SOPs
- Step-by-Step Guides
- Documentation
- Process Documentation
- AI Agents
- MCP
- macOS
- Knowledge Management
token_bound: false
token_urls: []
---
