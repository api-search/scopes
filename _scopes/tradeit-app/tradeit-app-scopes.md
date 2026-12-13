---
api_specs:
- filename: tradeit-app-brokerageconnection-api-openapi.yml
  format: yaml
  label: Trade It Brokerage Connection API
  slug: tradeit-app-brokerageconnection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-brokerageconnection-api-openapi.yml
- filename: tradeit-app-partner-api-openapi.yml
  format: yaml
  label: Trade It Partner API
  slug: tradeit-app-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-partner-api-openapi.yml
- filename: tradeit-app-tool-api-openapi.yml
  format: yaml
  label: Trade It Tool API
  slug: tradeit-app-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-tool-api-openapi.yml
authorization_urls:
- https://auth.tradeit.app/auth/v1/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Trade It Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Trade It publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Trade It API on a user''s behalf.


  Tokens are issued from https://auth.tradeit.app/auth/v1/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Trade It
provider_slug: tradeit-app
schemes:
- flows:
  - authorizationUrl: https://auth.tradeit.app/auth/v1/authorize
    flow: authorizationCode
    tokenUrl: https://auth.tradeit.app/auth/v1/token
  name: OAuth2
  source: openapi/tradeit-app-openapi.json
scope_count: 7
scope_names:
- asset:read
- brokerage:read
- brokerage:write
- tool:execute
- trade:read
- trade:write
- user:read
scopes:
- description: Read market asset metadata and prices.
  flows:
  - authorizationCode
  scope: asset:read
- description: Read linked brokerage accounts and balances.
  flows:
  - authorizationCode
  scope: brokerage:read
- description: Create, update, or delete brokerage connections.
  flows:
  - authorizationCode
  scope: brokerage:write
- description: Execute Trade It MCP and agent tools.
  flows:
  - authorizationCode
  scope: tool:execute
- description: Read trade history and order state.
  flows:
  - authorizationCode
  scope: trade:read
- description: Create draft trades and order updates.
  flows:
  - authorizationCode
  scope: trade:write
- description: Read the authenticated Trade It user profile.
  flows:
  - authorizationCode
  scope: user:read
slug: tradeit-app-scopes
source_filename: tradeit-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradeit-app-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/tradeit-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.tradeit.app/auth/v1/authorize\n    tokenUrl: https://auth.tradeit.app/auth/v1/token\nscopes:\n- scope: asset:read\n  description: Read market asset metadata and prices.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n- scope: brokerage:read\n  description: Read linked brokerage accounts and balances.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n- scope: brokerage:write\n  description: Create, update, or delete brokerage connections.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n- scope: tool:execute\n  description: Execute Trade It MCP and agent tools.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n- scope:\
  \ trade:read\n  description: Read trade history and order state.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n- scope: trade:write\n  description: Create draft trades and order updates.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n- scope: user:read\n  description: Read the authenticated Trade It user profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tradeit-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradeit-app/scopes/tradeit-app-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Brokerage API
- Trading SDK
- AI Integration
- Embedded trading
- Discord Bot
- ChatGPT integration
- iOS App
token_bound: false
token_urls:
- https://auth.tradeit.app/auth/v1/token
---
