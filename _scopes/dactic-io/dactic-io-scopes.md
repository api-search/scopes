---
authorization_urls: []
description: ''
docs: https://mcp.app.dactic.io/mcp/status
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Dactic Scopes
name_suffix: OAuth Scopes
note: Scope names are advertised in OAuth metadata without descriptions. The /mcp/status document lists tool families A_fleet, B_grounding and C_knowledge, which correspond by name to the fleet/ground/knowledge scopes.
oauth_evidence: true
overview: 'Dactic publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dactic API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dactic
provider_slug: dactic-io
schemes: []
scope_count: 7
scope_names:
- openid
- offline_access
- mcp/mcp:tools
- mcp/mcp:fleet
- mcp/mcp:ground
- mcp/mcp:knowledge
- mcp/mcp:usage:org
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: mcp/mcp:tools
- description: ''
  flows: []
  scope: mcp/mcp:fleet
- description: ''
  flows: []
  scope: mcp/mcp:ground
- description: ''
  flows: []
  scope: mcp/mcp:knowledge
- description: ''
  flows: []
  scope: mcp/mcp:usage:org
slug: dactic-io-scopes
source_filename: dactic-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.app.dactic.io/.well-known/oauth-authorization-server\n- https://mcp.app.dactic.io/.well-known/oauth-protected-resource\ndocs: https://mcp.app.dactic.io/mcp/status\nscopes:\n- name: openid\n  description: null\n  advertised_by: oauth-authorization-server, oauth-protected-resource\n- name: offline_access\n  description: null\n  advertised_by: oauth-authorization-server\n- name: mcp/mcp:tools\n  description: null\n  advertised_by: oauth-authorization-server, oauth-protected-resource\n- name: mcp/mcp:fleet\n  description: null\n  advertised_by: oauth-authorization-server, oauth-protected-resource\n- name: mcp/mcp:ground\n  description: null\n  advertised_by: oauth-authorization-server, oauth-protected-resource\n- name: mcp/mcp:knowledge\n  description: null\n  advertised_by: oauth-authorization-server, oauth-protected-resource\n- name: mcp/mcp:usage:org\n  description: null\n  advertised_by: oauth-authorization-server,\
  \ oauth-protected-resource\nnote: Scope names are advertised in OAuth metadata without descriptions. The /mcp/status document lists tool families A_fleet, B_grounding and C_knowledge, which correspond by name to the fleet/ground/knowledge scopes.\n"
source_yaml_url: https://artifacts.apis.io/dactic-io/scopes/dactic-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- AI Agents
- Context Engineering
- Knowledge Management
- MCP
- Enterprise AI
token_bound: false
token_urls: []
---
