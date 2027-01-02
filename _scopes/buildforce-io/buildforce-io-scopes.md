---
authorization_urls: []
description: ''
docs: https://www.wrenk.ai/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Wrenk Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Wrenk publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wrenk API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wrenk
provider_slug: buildforce-io
schemes: []
scope_count: 3
scope_names:
- mcp.read
- mcp.write
- offline_access
scopes:
- description: Listed in scopes_supported of the MCP protected-resource and authorization-server metadata (no per-scope description published).
  flows: []
  scope: mcp.read
- description: Listed in scopes_supported of the MCP protected-resource and authorization-server metadata (no per-scope description published).
  flows: []
  scope: mcp.write
- description: Refresh-token issuance (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: buildforce-io-scopes
source_filename: buildforce-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source:

  - https://mcp.buildforce.io/.well-known/oauth-protected-resource

  - https://mcp.buildforce.io/.well-known/oauth-authorization-server

  docs: https://www.wrenk.ai/docs/mcp

  api: Wrenk MCP connector

  scopes:

  - {name: mcp.read, description: Listed in scopes_supported of the MCP protected-resource and authorization-server metadata (no per-scope description published).}

  - {name: mcp.write, description: Listed in scopes_supported of the MCP protected-resource and authorization-server metadata (no per-scope description published).}

  - {name: offline_access, description: Refresh-token issuance (grant_types_supported includes refresh_token).}

  '
source_yaml_url: https://artifacts.apis.io/buildforce-io/scopes/buildforce-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Salesforce
- HubSpot
- ServiceNow
- MCP
- AI Agents
- Health Checks
- DevOps
- Configuration Management
token_bound: false
token_urls: []
---
