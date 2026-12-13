---
api_specs:
- filename: 2328-openapi-generated.yml
  format: yaml
  label: 2328 API
  slug: 2328-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2328/openapi/_ae-authored/2328-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: 2328 Scopes
name_suffix: OAuth Scopes
note: Scopes of the merchant MCP server's OAuth authorization server (https://mcp.2328.io); the REST API itself uses HMAC request signing, not OAuth.
oauth_evidence: true
overview: '2328 publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the 2328 API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: '2328'
provider_slug: '2328'
schemes: []
scope_count: 12
scope_names:
- wallet:read
- market:read
- invoice:read
- invoice:create
- static-wallet:read
- static-wallet:create
- static-wallet:update
- payout:read
- payout:quote
- payout:create
- convert:quote
- convert:execute
scopes:
- description: ''
  flows: []
  scope: wallet:read
- description: ''
  flows: []
  scope: market:read
- description: ''
  flows: []
  scope: invoice:read
- description: ''
  flows: []
  scope: invoice:create
- description: ''
  flows: []
  scope: static-wallet:read
- description: ''
  flows: []
  scope: static-wallet:create
- description: ''
  flows: []
  scope: static-wallet:update
- description: ''
  flows: []
  scope: payout:read
- description: ''
  flows: []
  scope: payout:quote
- description: ''
  flows: []
  scope: payout:create
- description: ''
  flows: []
  scope: convert:quote
- description: ''
  flows: []
  scope: convert:execute
slug: 2328-scopes
source_filename: 2328-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: 2328 OAuth scopes

  generated: ''2026-12-02''

  method: probed

  source: https://mcp.2328.io/.well-known/oauth-protected-resource

  note: Scopes of the merchant MCP server''s OAuth authorization server (https://mcp.2328.io); the REST API itself uses HMAC request signing, not OAuth.

  scopes: [{name: wallet:read}, {name: market:read}, {name: invoice:read}, {name: invoice:create}, {name: static-wallet:read}, {name: static-wallet:create}, {name: static-wallet:update}, {name: payout:read}, {name: payout:quote}, {name: payout:create}, {name: convert:quote}, {name: convert:execute}]

  '
source_yaml_url: https://artifacts.apis.io/2328/scopes/2328-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Fintech
- Cryptocurrency
- Payments
- Stablecoins
- Payouts
- Crypto Cards
token_bound: false
token_urls: []
---
