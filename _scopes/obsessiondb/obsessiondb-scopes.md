---
authorization_urls: []
description: ''
docs: https://obsessiondb.com/docs/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ObsessionDB Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ObsessionDB publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ObsessionDB API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ObsessionDB
provider_slug: obsessiondb
schemes: []
scope_count: 8
scope_names:
- services:read
- workbench:query
- monitoring:read
- alerts:read
- openid
- profile
- email
- offline_access
scopes:
- description: List your services (list_services).
  flows: []
  scope: services:read
- description: Run SQL against your services (run_sql).
  flows: []
  scope: workbench:query
- description: Read the monitoring archive (all monitoring_* tools).
  flows: []
  scope: monitoring:read
- description: Read your alerts and rules.
  flows: []
  scope: alerts:read
- description: OpenID Connect sign-in (listed in scopes_supported of the protected-resource metadata).
  flows: []
  scope: openid
- description: OpenID Connect profile claims (scopes_supported).
  flows: []
  scope: profile
- description: OpenID Connect email claim (scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (scopes_supported; grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: obsessiondb-scopes
source_filename: obsessiondb-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: ObsessionDB OAuth scopes

  generated: ''2026-12-23''

  method: searched

  source: https://obsessiondb.com/docs/mcp-server

  docs: https://obsessiondb.com/docs/mcp-server

  metadata: https://console-api.obsessiondb.com/.well-known/oauth-protected-resource

  scopes:

  - {name: services:read, description: List your services (list_services)., surface: mcp}

  - {name: workbench:query, description: Run SQL against your services (run_sql)., surface: mcp}

  - {name: monitoring:read, description: Read the monitoring archive (all monitoring_* tools)., surface: mcp}

  - {name: alerts:read, description: Read your alerts and rules., surface: mcp}

  - {name: openid, description: OpenID Connect sign-in (listed in scopes_supported of the protected-resource metadata)., surface: oidc}

  - {name: profile, description: OpenID Connect profile claims (scopes_supported)., surface: oidc}

  - {name: email, description: OpenID Connect email claim (scopes_supported)., surface: oidc}

  - {name: offline_access, description: Refresh tokens (scopes_supported; grant_types_supported includes refresh_token)., surface: oidc}

  '
source_yaml_url: https://artifacts.apis.io/obsessiondb/scopes/obsessiondb-scopes.yml
summary_line: 8 scopes
tags:
- Company
- ClickHouse
- Database
- Data Warehouse
- Analytics
- OLAP
- MCP
- Agents
- Cloud
- Schema Management
token_bound: false
token_urls: []
---
