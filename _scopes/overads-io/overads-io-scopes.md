---
api_specs:
- filename: overads-io-public-api-mcp-api-openapi.yml
  format: yaml
  label: overads Public API MCP API
  slug: overads-io-public-api-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overads-io/openapi/overads-io-public-api-mcp-api-openapi.yml
- filename: overads-io-public-api-v1-api-openapi.yml
  format: yaml
  label: overads Public API V1 API
  slug: overads-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overads-io/openapi/overads-io-public-api-v1-api-openapi.yml
authorization_urls: []
description: ''
docs: https://overads.io/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: overads Scopes
name_suffix: OAuth Scopes
note: These are API-key scopes chosen when a key is created (the OpenAPI declares no oauth2 scheme). Each route declares the scope it needs; a call without it answers 403 SCOPE_MISSING. On the MCP server the same scopes decide which tools tools/list returns.
oauth_evidence: true
overview: 'overads publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the overads API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: overads
provider_slug: overads-io
schemes: []
scope_count: 8
scope_names:
- posts:read
- posts:write
- connections:read
- media:write
- analytics:read
- workflows:run
- webhooks:manage
- workspaces:manage
scopes:
- description: Read posts and their per-account delivery log
  flows: []
  scope: posts:read
- description: Create, edit, schedule, cancel and publish posts
  flows: []
  scope: posts:write
- description: List connected social accounts and their token health
  flows: []
  scope: connections:read
- description: Upload media and ingest media by URL
  flows: []
  scope: media:write
- description: Read ad accounts, metrics and the landing-page crawl
  flows: []
  scope: analytics:read
- description: Trigger workflows and read their runs
  flows: []
  scope: workflows:run
- description: Register and manage outbound webhooks
  flows: []
  scope: webhooks:manage
- description: Create client workspaces, mint their keys and hosted connect links, and ask for any change a member can make (each waits for a member to confirm it in the app)
  flows: []
  scope: workspaces:manage
slug: overads-io-scopes
source_filename: overads-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source: https://overads.io/docs/authentication.md

  docs: https://overads.io/docs/authentication

  note: These are API-key scopes chosen when a key is created (the OpenAPI declares no oauth2 scheme). Each route declares the scope it needs; a call without it answers 403 SCOPE_MISSING. On the MCP server the same scopes decide which tools tools/list returns.

  scopes:

  - {name: ''posts:read'', description: Read posts and their per-account delivery log}

  - {name: ''posts:write'', description: ''Create, edit, schedule, cancel and publish posts''}

  - {name: ''connections:read'', description: List connected social accounts and their token health}

  - {name: ''media:write'', description: Upload media and ingest media by URL}

  - {name: ''analytics:read'', description: ''Read ad accounts, metrics and the landing-page crawl''}

  - {name: ''workflows:run'', description: Trigger workflows and read their runs}

  - {name: ''webhooks:manage'', description: Register and manage outbound webhooks}

  - {name: ''workspaces:manage'', description: ''Create client workspaces, mint their keys and hosted connect links, and ask for any change a member can make (each waits for a member to confirm it in the app)''}

  '
source_yaml_url: https://artifacts.apis.io/overads-io/scopes/overads-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Marketing Automation
- Social Media
- Advertising
- AI Agents
- Sales Outreach
- MCP
token_bound: false
token_urls: []
---
