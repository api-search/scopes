---
api_specs:
- filename: lumitra-io-openapi-generated.yml
  format: yaml
  label: Lumitra Public Intelligence API
  slug: public-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitra-io/openapi/_ae-authored/lumitra-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Lumitra Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Lumitra publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Lumitra API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Lumitra
provider_slug: lumitra-io
schemes: []
scope_count: 4
scope_names:
- offline_access
- openid
- profile
- email
scopes:
- description: Refresh-token access; the only scope the MCP protected-resource document lists in scopes_supported.
  flows: []
  scope: offline_access
- description: OIDC sign-in (authorization server scopes_supported).
  flows: []
  scope: openid
- description: OIDC profile claims (authorization server scopes_supported).
  flows: []
  scope: profile
- description: OIDC email claim (authorization server scopes_supported).
  flows: []
  scope: email
slug: lumitra-io-scopes
source_filename: lumitra-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.lumitra.io/.well-known/oauth-protected-resource/mcp\n- https://auth.lumitra.io/.well-known/oauth-authorization-server\nscopes:\n- name: offline_access\n  description: Refresh-token access; the only scope the MCP protected-resource document lists in scopes_supported.\n  source: https://api.lumitra.io/.well-known/oauth-protected-resource/mcp\n- name: openid\n  description: OIDC sign-in (authorization server scopes_supported).\n  source: https://auth.lumitra.io/.well-known/oauth-authorization-server\n- name: profile\n  description: OIDC profile claims (authorization server scopes_supported).\n  source: https://auth.lumitra.io/.well-known/oauth-authorization-server\n- name: email\n  description: OIDC email claim (authorization server scopes_supported).\n  source: https://auth.lumitra.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/lumitra-io/scopes/lumitra-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Restaurant
- Sales Intelligence
- B2B Data
- MCP
- Artificial Intelligence
- CRM
- Data
token_bound: false
token_urls: []
---
