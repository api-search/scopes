---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Hoplaa Scopes
name_suffix: OAuth Scopes
note: scopes_supported as advertised by the authorization server named in https://hoplaa.io/.well-known/oauth-protected-resource. These are standard OpenID Connect scopes; Hoplaa documents no product-specific scopes for its MCP server.
oauth_evidence: true
overview: 'Hoplaa publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hoplaa API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hoplaa
provider_slug: hoplaa-io
schemes: []
scope_count: 5
scope_names:
- openid
- profile
- email
- phone
- offline_access
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: phone
- description: Refresh-token issuance (refresh_token grant is advertised).
  flows: []
  scope: offline_access
slug: hoplaa-io-scopes
source_filename: hoplaa-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://vjfyxuyiizzobgxwyuag.supabase.co/.well-known/oauth-authorization-server/auth/v1\nnote: scopes_supported as advertised by the authorization server named in https://hoplaa.io/.well-known/oauth-protected-resource. These are standard OpenID Connect scopes; Hoplaa documents no product-specific scopes for its MCP server.\nscopes:\n- name: openid\n  standard: OpenID Connect\n- name: profile\n  standard: OpenID Connect\n- name: email\n  standard: OpenID Connect\n- name: phone\n  standard: OpenID Connect\n- name: offline_access\n  standard: OpenID Connect\n  description: Refresh-token issuance (refresh_token grant is advertised).\n"
source_yaml_url: https://artifacts.apis.io/hoplaa-io/scopes/hoplaa-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Meal Planning
- Groceries
- Food
- Consumer
- MCP
- Belgium
token_bound: false
token_urls: []
---
