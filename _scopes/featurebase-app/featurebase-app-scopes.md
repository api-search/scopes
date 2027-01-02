---
api_specs:
- filename: featurebase-app-openapi-generated.yml
  format: yaml
  label: Featurebase API
  slug: featurebase-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featurebase-app/openapi/_ae-authored/featurebase-app-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://help.featurebase.app/api-reference/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Featurebase Scopes
name_suffix: OAuth Scopes
note: Per-operation requirements are published as an x-mcp-scope extension on each operation of the provider's spec (spec itself not publicly downloadable); insufficient scope returns 403 insufficient_scope with an RFC 6750 WWW-Authenticate challenge. Scopes also advertised by https://mcp.featurebase.app/.well-known/oauth-protected-resource (200).
oauth_evidence: true
overview: 'Featurebase publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Featurebase API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Featurebase
provider_slug: featurebase-app
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Every read operation, including GET endpoints and designated search or preview POST endpoints.
  flows: []
  scope: mcp:read
- description: Every mutation (POST/PATCH/PUT/DELETE) plus reads of trusted admin-authored configuration; blocked from reading untrusted content.
  flows: []
  scope: mcp:write
slug: featurebase-app-scopes
source_filename: featurebase-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Featurebase OAuth scopes\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://help.featurebase.app/api-reference/authentication.md\ndocs: https://help.featurebase.app/api-reference/authentication\nscopes:\n  - name: mcp:read\n    description: Every read operation, including GET endpoints and designated search or preview POST endpoints.\n  - name: mcp:write\n    description: Every mutation (POST/PATCH/PUT/DELETE) plus reads of trusted admin-authored configuration; blocked from reading untrusted content.\nnote: Per-operation requirements are published as an x-mcp-scope extension on each operation of the provider's spec (spec itself not publicly downloadable); insufficient scope returns 403 insufficient_scope with an RFC 6750 WWW-Authenticate challenge. Scopes also advertised by https://mcp.featurebase.app/.well-known/oauth-protected-resource (200).\n"
source_yaml_url: https://artifacts.apis.io/featurebase-app/scopes/featurebase-app-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Customer Feedback
- Customer Service
- Help Desk
- Changelog
- Roadmaps
- MCP
- Webhook
- AI Agents
token_bound: false
token_urls: []
---
