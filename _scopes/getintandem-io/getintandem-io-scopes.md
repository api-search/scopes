---
api_specs:
- filename: getintandem-io-mcp-api-openapi.yml
  format: yaml
  label: Intandem MCP API
  slug: getintandem-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getintandem-io/openapi/getintandem-io-mcp-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.getintandem.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Intandem Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Intandem publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Intandem API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Intandem
provider_slug: getintandem-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- profile
scopes:
- description: Read-only workspace MCP tools (company profile, opportunities, recompetes, briefs, bid workspaces, teaming partners).
  flows: []
  scope: mcp:read
- description: 'Write mutations: manage_pipeline move_stage/create_task/complete_task and open_bid_workspace.'
  flows: []
  scope: mcp:write
- description: Profile scope listed in scopes_supported.
  flows: []
  scope: profile
slug: getintandem-io-scopes
source_filename: getintandem-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Intandem OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.getintandem.io/mcp; https://contracts.getintandem.io/.well-known/oauth-protected-resource\ndocs: https://www.getintandem.io/mcp\nscopes:\n- name: mcp:read\n  description: Read-only workspace MCP tools (company profile, opportunities, recompetes, briefs, bid workspaces, teaming\n    partners).\n- name: mcp:write\n  description: 'Write mutations: manage_pipeline move_stage/create_task/complete_task and open_bid_workspace.'\n- name: profile\n  description: Profile scope listed in scopes_supported.\n"
source_yaml_url: https://artifacts.apis.io/getintandem-io/scopes/getintandem-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Government Contracting
- Procurement
- Federal Acquisition Regulation
- MCP
- Small Business
- Public Sector
token_bound: false
token_urls: []
---
