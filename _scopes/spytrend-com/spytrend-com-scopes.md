---
api_specs:
- filename: spytrend-com-ads-api-openapi.yml
  format: yaml
  label: Spytrend Ads API
  slug: spytrend-com-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-ads-api-openapi.yml
- filename: spytrend-com-entities-api-openapi.yml
  format: yaml
  label: Spytrend Entities API
  slug: spytrend-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-entities-api-openapi.yml
- filename: spytrend-com-trends-api-openapi.yml
  format: yaml
  label: Spytrend Trends API
  slug: spytrend-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-trends-api-openapi.yml
authorization_urls:
- https://mcp.spytrend.com/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Spytrend Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Spytrend publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Spytrend API on a user''s behalf.


  Tokens are issued from https://mcp.spytrend.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Spytrend
provider_slug: spytrend-com
schemes:
- description: 'OAuth 2.1 + PKCE. Metadata: https://mcp.spytrend.com/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://mcp.spytrend.com/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://mcp.spytrend.com/oauth2/token
  name: oauth2
  source: openapi/spytrend-com-api-openapi.yml
- description: 'OAuth 2.1 + PKCE. Metadata: https://mcp.spytrend.com/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://mcp.spytrend.com/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://mcp.spytrend.com/oauth2/token
  name: oauth2
  source: openapi/spytrend-com-openapi.yml
scope_count: 1
scope_names:
- mcp:read
scopes:
- description: Read-only access to the data tools
  flows:
  - authorizationCode
  scope: mcp:read
slug: spytrend-com-scopes
source_filename: spytrend-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/spytrend-com-api-openapi.yml, openapi/spytrend-com-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/spytrend-com-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.spytrend.com/oauth2/auth\n    tokenUrl: https://mcp.spytrend.com/oauth2/token\n  description: 'OAuth 2.1 + PKCE. Metadata: https://mcp.spytrend.com/.well-known/oauth-authorization-server'\n- name: oauth2\n  source: openapi/spytrend-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.spytrend.com/oauth2/auth\n    tokenUrl: https://mcp.spytrend.com/oauth2/token\n  description: 'OAuth 2.1 + PKCE. Metadata: https://mcp.spytrend.com/.well-known/oauth-authorization-server'\nscopes:\n- scope: mcp:read\n  description: Read-only access to the data tools\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/spytrend-com-api-openapi.yml\n  - openapi/spytrend-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/spytrend-com/scopes/spytrend-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Ad research
- Media Buying
- Ad Spy
- Content AI
- Influencer Data
- E-commerce Intelligence
- Search arbitrage
- Startup Intelligence
token_bound: false
token_urls:
- https://mcp.spytrend.com/oauth2/token
---
