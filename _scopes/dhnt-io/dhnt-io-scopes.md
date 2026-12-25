---
authorization_urls: []
description: ''
docs: https://ai.dhnt.io/connect.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: DHNT Inc. Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'DHNT Inc. publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DHNT Inc. API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DHNT Inc.
provider_slug: dhnt-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: Listed in scopes_supported of the Cloudbox MCP gateway; no per-scope description is published.
  flows: []
  scope: mcp:read
- description: Listed in scopes_supported of the Cloudbox MCP gateway; no per-scope description is published.
  flows: []
  scope: mcp:write
- description: Listed in scopes_supported (refresh_token grant is supported).
  flows: []
  scope: offline_access
slug: dhnt-io-scopes
source_filename: dhnt-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://ai.dhnt.io/.well-known/oauth-protected-resource\ndocs: https://ai.dhnt.io/connect.md\nname: DHNT OAuth scopes\nscopes:\n- name: mcp:read\n  description: Listed in scopes_supported of the Cloudbox MCP gateway; no per-scope description is published.\n- name: mcp:write\n  description: Listed in scopes_supported of the Cloudbox MCP gateway; no per-scope description is published.\n- name: offline_access\n  description: Listed in scopes_supported (refresh_token grant is supported).\n"
source_yaml_url: https://artifacts.apis.io/dhnt-io/scopes/dhnt-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Agents
- MCP
- Self-Hosting
- Developer Tools
- Mesh Networking
- Agent Skills
token_bound: false
token_urls: []
---
