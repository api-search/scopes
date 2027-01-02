---
api_specs:
- filename: leadbase-io-operations-api-openapi.yml
  format: yaml
  label: Leadbase Operations API
  slug: leadbase-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadbase-io/openapi/leadbase-io-operations-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.leadbase.io/docs/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Leadbase Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Leadbase publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Leadbase API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Leadbase
provider_slug: leadbase-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: Permits reads (tools_directory, tools_search, tools_describe, billing_get; read operations).
  flows: []
  scope: mcp:read
- description: Permits authorized writes and metered operations (tools_run and non-read HTTP operations).
  flows: []
  scope: mcp:write
- description: Requested by device-authorization clients that need refresh tokens (documented on the MCP setup page).
  flows: []
  scope: offline_access
slug: leadbase-io-scopes
source_filename: leadbase-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.leadbase.io/docs/api/authentication\n- https://www.leadbase.io/.well-known/oauth-protected-resource\ndocs: https://www.leadbase.io/docs/api/authentication\nscopes:\n- scope: mcp:read\n  description: Permits reads (tools_directory, tools_search, tools_describe, billing_get; read operations).\n- scope: mcp:write\n  description: Permits authorized writes and metered operations (tools_run and non-read HTTP operations).\n- scope: offline_access\n  description: Requested by device-authorization clients that need refresh tokens (documented on the MCP setup page).\n  docs: https://www.leadbase.io/docs/settings/mcp\nresources:\n- https://www.leadbase.io/api\n- https://www.leadbase.io/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/leadbase-io/scopes/leadbase-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Lead Generation
- B2B Data
- Data Enrichment
- Sales Intelligence
- MCP
- AI Agents
- Prospecting
token_bound: false
token_urls: []
---
