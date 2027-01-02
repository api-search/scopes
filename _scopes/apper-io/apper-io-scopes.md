---
api_specs:
- filename: apper-io-openapi-generated.yml
  format: yaml
  label: Apper REST API
  slug: apper-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apper-io/openapi/_ae-authored/apper-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Apper Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Apper publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Apper API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Apper
provider_slug: apper-io
schemes: []
scope_count: 1
scope_names:
- app:manage
scopes:
- description: Scope advertised in scopes_supported by the Apper MCP protected-resource metadata (create and manage apps in the user's Apper account).
  flows: []
  scope: app:manage
slug: apper-io-scopes
source_filename: apper-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Apper OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.apper.io/.well-known/oauth-protected-resource/v1.1/connect\nscopes:\n- name: app:manage\n  description: Scope advertised in scopes_supported by the Apper MCP protected-resource metadata (create and manage apps in the user's Apper account).\n  api: Apper MCP Connector\n"
source_yaml_url: https://artifacts.apis.io/apper-io/scopes/apper-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI App Builder
- No-Code
- Low-Code
- Database
- Backend-as-a-Service
- MCP
- App Development
token_bound: false
token_urls: []
---
